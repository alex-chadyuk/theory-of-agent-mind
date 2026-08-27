# Assumption: CI Cycles Are an Adversarial Resource — Minimise to One per PR

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/commands/execute.md`, Line 19
- **Quote**:
> > **AISDLC-218 — 1 CI run per PR.** Prior to this change, opening the PR before reviewers completed triggered CI run #1 (failing verify-attestation), then the attestation chore commit triggered CI run #2. The fix: the developer opens the PR as a **draft** (`gh pr create --draft`). Reviewers run + attestation signs while still draft. Step 13 calls `gh pr ready` to flip draft→ready_for_review, which triggers CI exactly once on the fully-signed, reviewer-approved state. ~50% CI-minute reduction per PR.

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 38-40 — "Why rebase-before-push is mandatory"
> **Cost per occurrence: 2x CI cycles + manual operator action + delay before merge.**

- **File**: `ai-sdlc-plugin/agents/developer.md`, Line 32 — Definition of Done item 4:
> Opened a pull request as DRAFT via `gh pr create --draft` and captured the PR URL (AISDLC-218: draft PRs prevent CI from firing before reviewers + attestation sign complete…)

## The Assumption

AI-SDLC treats CI cycles as a *bounded adversarial resource* and explicitly targets **one CI run per PR**. The framework's architectural decisions are tuned for this: PRs open as draft so CI doesn't fire prematurely; reviewers + attestation complete while still draft; `gh pr ready` flips to ready-for-review as the last step. The framework calls out 50% CI-minute reduction as a quantitative gain — making the cost-target explicit and measurable.

## Why This Is an Assumption

The alternative is to treat CI cycles as effectively free (modern CI on free tiers, or paid plans where extra minutes are cheap). AI-SDLC's view: at autonomous-orchestrator scale (dispatch N parallel tasks throughout the day), CI cost compounds, and saving 1 CI run per PR scales with the framework's throughput aspirations. This is `strong-default` because the framework optimises for it heavily but doesn't crash if a PR opens non-draft — the gain is statistical, not load-bearing. It is an assumption because the framework operationalises "1 CI run per PR" as a *first-class* design constraint, equal weight with correctness — a different framework might prioritise simpler PR-open semantics over CI cycle count.

## Implications

- The developer's Definition of Done makes draft-PR mandatory (item 4 of 4).
- `/ai-sdlc execute` Step 13 explicitly flips draft → ready-for-review only after attestation and reviewers complete.
- The pre-push hook chain attests locally so CI doesn't need to re-run attestation as a fix-up.
- The rebase-before-push rule prevents the "PR opens behind main, two CI cycles + operator action" pattern.
- `auto-enable-auto-merge.yml` sets `--auto` so CI on the rebased SHA merges without a third cycle.
- The framework's draft-PR pattern is the architectural commitment; the "ai-sdlc/pr-ready" rollup gate is the verification.

## Dependencies and Conflicts

### Depends On
- GitHub's draft-PR semantics (CI doesn't fire on draft state for `paths-ignore` workflows; merges trigger CI on ready-for-review).
- The merge-queue strategy on `main` accepting `--auto`-marked PRs.

### Conflicts With
- Frameworks that assume CI is free.
- Workflows that *want* CI to fire on draft PRs (e.g., to catch broken builds early).

### Related Patterns
- Draft-then-ready pattern.
- Rebase-before-push pattern as part of the same cost-minimisation play.
- Quantified-cost-target pattern ("50% CI-minute reduction").

### Related Interceptions
- The draft-PR-as-default pattern is a structural interception against premature CI firing.
- The pre-push attestation hook prevents the "attest in CI" pattern that would add a cycle.

### Theory Linkage
Linked to the **economic theory** (cost-quality-tradeoff): CI minutes are a quantified cost the framework tracks and minimises. Linked to the **threat-model** (environment-adversarial): excess CI runs are modelled as an adversarial cost the framework structurally pre-empts.
