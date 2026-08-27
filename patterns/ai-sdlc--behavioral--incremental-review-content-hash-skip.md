# Pattern: Incremental Review via Content-Hash Skip

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1, AISDLC-142)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery (with context-hygiene component)
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 398-525
- **Quote**:
> ### Step 7a-bis — Incremental review gate (AISDLC-142)
>
> Pre-AISDLC-142 every push fed each spawned reviewer the FULL PR diff, even when only 5 lines changed since the prior approval. Now we layer a content-hash gate ON TOP of the classifier subset: the same `contentHashV3` algorithm CI uses for attestation tells us whether anything materially changed since the last review.
>
> The gate has three branches (decided by `cli-incremental-decide`, which is fail-open in the same shape as `cli-classify-pr`):
>
> - **`unchanged`** — content-hash matches the marker → SKIP all spawned reviewers, write auto-approved verdicts directly. Update marker with the same hash + new SHA. (AC #3)
> - **`delta-only`** — hash differs AND delta is within the safety threshold (default 200 lines, no new top-level dirs) → spawn the classifier-selected reviewers against `git diff <last-reviewed-sha>...HEAD` (delta only) PLUS a "the FULL PR diff was reviewed earlier; this incremental review only covers the delta from <sha>" preamble. Reviewer verdicts STILL apply to the whole PR. (AC #4)
> - **`no-marker` / `delta-too-large` / `new-top-level-dir`** — fall back to FULL review against `/tmp/pr-diff-${TASK_ID}.txt`. (AC #5, plus first-push)

### Additional Occurrences

**Marker storage**: a single PR comment whose body contains `<!-- ai-sdlc:last-reviewed-contenthash:<base64url-json> -->` (idempotent marker pattern).

**Trusted authors filter** (`commands/execute.md` lines 416-457): the marker is filtered by trusted authors at the jq boundary before parsing:
> Filter PR comments to TRUSTED AUTHORS at the jq boundary BEFORE the marker is parsed. Without this filter ANY GitHub user could post a comment carrying a forged `<!-- ai-sdlc:last-reviewed-contenthash:<base64url> -->` marker (the contentHash is publicly computable from the PR diff), causing the next push to skip all 3 reviewers + auto-approve + satisfy the required-merge-gate check. This is an authorization-bypass with the same blast radius as a forged review approval.

**Composability with classifier** (line 523):
> **Composes with Step 7a (AISDLC-141, AC #7).** The classifier runs FIRST and decides WHICH reviewers to spawn (the `$SELECTED` subset). The incremental gate then decides WHAT each one reads (skip / delta / full).

**Marker upsert** (Step 11c): the marker is updated AFTER the draft PR is created (relocated from Step 8.5 by AISDLC-218 / AISDLC-220 fix).

## Pattern Description

The framework uses a **content-hash marker stored as a PR comment** to track the last-reviewed state of each PR. On every push, the framework consults the marker to decide whether reviewer dispatch is needed:

1. **First push**: no marker exists → spawn full review against the complete PR diff
2. **Subsequent push, content unchanged**: marker's content hash matches current HEAD's content hash → **skip all reviewers**, write auto-approved verdicts, update marker with the new SHA
3. **Subsequent push, small delta**: hash differs, delta < 200 lines, no new top-level dirs → spawn classifier-selected reviewers against the delta-only diff, with a preamble explaining the incremental scope
4. **Subsequent push, large delta or structural change**: fall back to full review

The marker uses the **same `contentHashV3` algorithm** that the CI verifier uses for attestation — single source of truth for "did content materially change?"

**Trusted authors filter is load-bearing**: the marker comment must be authored by a trusted GitHub identity (the `github-actions` bot, OWNER, MEMBER, or COLLABORATOR association). Without this filter, anyone could forge a marker comment with a publicly-computable content hash and bypass review — same blast radius as a forged review approval.

## Underlying Theory

The framework's belief: **re-reviewing unchanged content is wasted work, but unsafe shortcuts in the review skip path are catastrophic.** Three motivating ideas:

1. **Cost optimisation**: in an autonomous loop with frequent rebases, the same PR may push 5-10 times before merge. Re-running 3 reviewers on each push is wasteful if the content is byte-identical to the last approval.

2. **Defense-in-depth against forged markers**: the content-hash marker would be a trivial security bypass without the trusted-authors filter. The framework's response is **two layers** — `gh --jq` filter at the boundary + `--comments-json-file` filter inside the CLI — keeping them in lock-step.

3. **Conservative fallback**: when in doubt (no marker, delta too large, new directories), the framework runs a full review. The skip path is the optimisation; the full path is the safety default.

The pattern composes with the classifier (Step 7a) and the marker upsert (Step 11c) to form a layered review-economics system: classifier decides who; incremental gate decides what they read; marker tracks state across pushes.

## Mechanism

### Structure

```
Push happens. After Step 7a (classifier):

Step 7a-bis — Incremental review gate:
  Fetch PR comments via gh
  Filter to trusted authors (github-actions, OWNER, MEMBER, COLLABORATOR)
  Extract marker: <!-- ai-sdlc:last-reviewed-contenthash:<base64url-json> -->
  Compute current content hash via contentHashV3

  Decision:
    if marker absent → FULL review (no skip baseline)
    elif current hash == marker.hash:
       INCR_SKIP=true → no reviewers spawn, write auto-approved verdicts
    elif (delta size < 200 lines AND no new top-level dirs):
       INCR_DELTA_ONLY=true → reviewers read only the delta + preamble
    else:
       FULL review

Step 7b — Spawn reviewers (or skip):
  if INCR_SKIP: write auto-approved verdicts, proceed to Step 8
  if INCR_DELTA_ONLY: reviewers read delta diff + preamble note
  else: reviewers read full PR diff

Step 11c — Update marker (post-PR-open):
  if approved: upsert idempotent marker comment
  if rejected: do NOT update marker (only ever binds to approved states)
```

### Enforcement

- `cli-incremental-decide` is the deterministic decision-maker (fail-open)
- The marker uses an idempotent format (`<!-- ai-sdlc:last-reviewed-contenthash:... -->`)
- Trusted authors filter is implemented in both `gh --jq` and the CLI's `--comments-json-file` flag — defense in depth
- Safety thresholds (200 lines, no new top-level dirs) are conservative defaults
- The marker is updated AFTER reviewers approve (Step 11c) — never before, to prevent a CHANGES_REQUESTED finding from silently binding the marker

### Variations

- **First push** (no marker): full review
- **Unchanged content** (rebase-only / cosmetic push): full skip + auto-approve
- **Delta-only** (small focused change): scoped reviewer dispatch
- **Large delta or new directories**: fall back to full review
- **Classifier + incremental compose**: classifier selects WHICH reviewers; incremental gate selects WHAT each reads

## Cross-References

### Relies On Assumptions
- contentHashV3 reliably distinguishes byte-identical from changed content
- A trusted-authors filter prevents marker forgery
- Small deltas can be safely scope-reviewed without re-reviewing the whole PR
- Reviewer verdicts bind to content hashes, not SHAs

### Protected By Interceptions
- Trusted authors filter at jq boundary + CLI boundary (defense in depth)
- Fail-open classifier: invocation failure → full review
- The marker is only updated on approved states (no CHANGES_REQUESTED binding)
- AISDLC-218 marker relocation: marker upsert happens AFTER draft PR is created (would otherwise fail silently)

### Composes With Patterns
- `ai-sdlc--organizational--classifier-gated-reviewer-subset` (Step 7a partner)
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` (same content-hash substrate)
- `ai-sdlc--organizational--idempotent-comment-marker-upsert`
- `ai-sdlc--cognitive--cli-does-math-llm-presents` (cli-incremental-decide is the deterministic stage)

### Instances Across Frameworks
- **No analogous pattern in the analyzed KB.** The high-frequency-push setting (autonomous orchestrator) is unique to AI-SDLC; other frameworks don't have the motivating economics.

### Theory Linkage
Serves **error-theory** (architectural side): the framework treats re-review of unchanged content as architectural waste and engineers a content-hash skip as the structural optimisation. Also serves the framework's economic motivations directly — this pattern is the most explicit "behavioral pattern with economic justification" in the framework.

## Economic Attributes
- **Cost Tier**: low (one comment fetch + hash compute + comparison; no LLM tokens spent when skip fires)
- **When to Skip**: never — the gate itself is the skip mechanism
- **Tradeoff**: gains review-cost reduction on rebase-heavy PRs at the cost of trusted-authors filter complexity + marker-state management
