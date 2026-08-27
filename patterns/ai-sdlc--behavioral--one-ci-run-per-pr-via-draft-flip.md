# Pattern: One CI Run Per PR via Draft-Flip Discipline

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1, AISDLC-218)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline (with incremental-delivery component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 19, 818-1040
- **Quote**:
> > **AISDLC-218 — 1 CI run per PR.** Prior to this change, opening the PR before reviewers completed triggered CI run #1 (failing verify-attestation), then the attestation chore commit triggered CI run #2. The fix: the developer opens the PR as a **draft** (`gh pr create --draft`). Reviewers run + attestation signs while still draft. Step 13 calls `gh pr ready` to flip draft→ready_for_review, which triggers CI exactly once on the fully-signed, reviewer-approved state. ~50% CI-minute reduction per PR.
>
> > **Why DRAFT? (AISDLC-218)** Opening the PR immediately as a regular PR triggers CI run #1 before reviewers have completed and before the attestation envelope is signed. Then the envelope chore commit (auto-produced by the pre-push hook) triggers CI run #2 — identical work done twice. The fix: open as draft first, run reviewers + sign while still draft, then flip draft→ready_for_review as the LAST step (Step 13). CI fires exactly once on the fully-signed state. Observed in 12+ PRs during the 2026-05-06 autopilot session; ~50% CI-minute savings per PR.

### Additional Occurrences

**Developer agent commits as draft** (`agents/developer.md` line 32):
> 4. **Opened a pull request as DRAFT via `gh pr create --draft` and captured the PR URL**

**Step 11b** (`commands/execute.md` line 898): `gh pr create --draft` is mandatory.

**Step 13** (`commands/execute.md` lines 1017-1040): `gh pr ready` is the single moment CI fires:
> This is the final step of the pipeline and the ONLY moment CI fires for this PR.

**Workflow audit** (`pipeline-cli/docs/aisdlc-218-workflow-changes.md`): documents which workflows need `ready_for_review` trigger types + job-level `if: github.event.pull_request.draft == false` guards to realise the full CI savings.

## Pattern Description

The framework treats CI runs as **a finite, billable resource** and structures the pipeline so each PR fires CI **exactly once**. The mechanism:

1. **Step 11a — Push branch** to origin (no PR yet; workflows fire only on `pull_request: opened/synchronize`, not on push)
2. **Step 11b — Open as draft**: `gh pr create --draft`. Workflows that skip drafts (via `if: !github.event.pull_request.draft` or `on: pull_request: { types: [ready_for_review] }`) do NOT fire
3. **Steps 7-10 (already run pre-push)** — reviewers approved, verdicts file written
4. **Pre-push attestation hook** signs the DSSE envelope as a separate chore commit
5. **Step 13 — `gh pr ready`** flips the PR from draft → ready_for_review. This is the **first** event all `ready_for_review`-gated workflows see. CI fires once on the fully-signed state.

The pattern depends on **workflow cooperation**: each required-check workflow must add `ready_for_review` to its trigger types AND a job-level `if: github.event.pull_request.draft == false` guard. The audit document `pipeline-cli/docs/aisdlc-218-workflow-changes.md` catalogues which workflows have made the migration.

The savings are quantified: **~50% CI-minute reduction per PR** (12+ PRs observed in the 2026-05-06 autopilot session). The pattern's surface cost — one extra `gh pr ready` call at the end of the pipeline — is negligible compared to the saved CI minutes.

## Underlying Theory

The framework's belief: **CI minutes are a real cost that scales linearly with autonomous PR volume, and naive draft/ready handling wastes ~50% of those minutes.** Three motivating ideas:

1. **CI-economics-aware design**: an autonomous orchestrator running tens of PRs per day cannot afford double-firing CI. The framework treats CI-spend as a budget to optimise.

2. **State-of-completion gating**: CI only makes sense to run when the PR is "complete" (reviewers approved + attestation signed). Running CI on intermediate states is wasted work — the result will be invalidated by the next state change.

3. **Workflow cooperation as a discipline**: the framework explicitly audits its workflows (`aisdlc-218-workflow-changes.md`) to ensure each one respects the draft-flip contract. A workflow that fires on `opened` regardless of draft state defeats the savings.

The pattern reflects the framework's broader **prefer mechanical over LLM** stance: the savings come from a `--draft` flag + a `gh pr ready` call, not from LLM intelligence. Once the pipeline is structured correctly, the savings are automatic.

## Mechanism

### Structure

```
Step 11a — Push:
  cd $worktree
  git push -u origin <branch>
    [pre-push hook chain fires — see ai-sdlc--organizational--pre-push-gate-load-bearing-order]
    [second push may be required if hook added a chore commit]
  → branch is on origin; no PR yet; no workflows fired

Step 11b — Open as draft:
  gh pr create --draft --title "..." --body "..." --base main --head <branch>
  → PR is open as draft
  → Workflows with `if: !draft` or `on: pull_request: { types: [ready_for_review] }`
    do NOT fire

Step 11c — Update incremental-review marker (idempotent comment)

Step 12 — Sibling-repo PRs (if permittedExternalPaths is non-empty)

Step 13 — gh pr ready <number>:
  → Flips draft → ready_for_review
  → Triggers all `ready_for_review` workflows ONCE
  → verify-attestation passes (envelope at HEAD)
  → ai-sdlc-review passes (envelope satisfies required check)
  → build/test/lint/coverage run against fully-reviewed state
  → ai-sdlc/pr-ready rollup succeeds
  → merge-queue picks up PR
```

### Enforcement

- `gh pr create --draft` is the only sanctioned creation form in the slash command body
- `gh pr ready` is positioned as Step 13 — the LAST step before cleanup
- Workflow audit document tracks each workflow's draft-flip migration status
- Pre-push attestation hook signs against the actual HEAD SHA so CI runs on a consistent state
- AISDLC-218 task ID is named in CLAUDE.md, execute.md, and the workflow audit doc
- Quantified savings (~50%) are stated in the prompts so the rationale is mentally vivid

### Variations

- **Standard PR** (full pipeline): draft → reviewers → attestation → ready → CI once
- **`[needs-human-attention]` PR** (Step 9 cap exceeded): opens with the flag; reviewers + attestation may or may not have completed; operator owns the flip
- **Sibling PRs** (Step 12): may or may not also use draft-flip discipline (depends on sibling repo's workflows)
- **Workflows still on `opened`**: pre-migration workflows still fire on draft open — partial savings until migration completes

## Cross-References

### Relies On Assumptions
- CI minutes scale with PR volume in autonomous mode
- Workflows can be migrated to `ready_for_review` triggers without breaking
- `gh pr ready` is reliable at flipping draft status
- Reviewers + attestation can complete fully while draft (no draft-gated checks block them)

### Protected By Interceptions
- The pre-push attestation hook ensures the envelope is at HEAD before any flip
- The `verify-attestation.yml` workflow runs on `ready_for_review` (not `opened`) per AISDLC-218
- The `ai-sdlc/pr-ready` rollup waits for the ready_for_review fire-once
- Workflow tests in `.github/workflows/__tests__/` catch trigger regressions

### Composes With Patterns
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate`
- `ai-sdlc--behavioral--chore-commit-after-failed-gate`
- `ai-sdlc--organizational--merge-queue-rollup-single-required-check`
- `ai-sdlc--behavioral--rebase-before-push-mandatory`

### Instances Across Frameworks
- **No analogous pattern in the analyzed KB.** Spec Kit, BMAD, OpenSpec, PRD-Taskmaster, Claude Code do not have autonomous-orchestrator volume that motivates this optimisation.
- This is a distinctive AI-SDLC contribution surfacing from operating the orchestrator at scale.

### Theory Linkage
Serves **error-theory** (architectural side): the framework treats CI-double-firing as an architectural inefficiency caused by event-ordering and engineers around it via the draft-flip protocol. Also serves the framework's economic motivations (CI-minute budget) — this is an "economic-shaped" pattern within the behavioral domain.

## Economic Attributes
- **Cost Tier**: low (one extra `gh pr ready` call) with high savings (~50% CI minutes per PR)
- **When to Skip**: workflows not yet migrated to `ready_for_review` triggers — partial savings only
- **Tradeoff**: gains ~50% CI-minute reduction at the cost of workflow-migration discipline + a slightly more complex pipeline (open-as-draft + flip-at-end)
