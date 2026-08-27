# Pattern: Merge-Queue Rollup as Single Required Check

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: review-gate
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CLAUDE.md (CI behavior section)
- **Lines**: in CLAUDE.md "## CI behavior"
- **Quote**:
> PR merge gate is the single rollup check `ai-sdlc/pr-ready` produced by `.github/workflows/ai-sdlc-gate.yml` (re-actors/alls-green pattern); see `docs/operations/quality-gate.md` for archetype gating, cutover, and rollback.

### Additional Occurrences

**Framework report on the quality assurance model** (`ai-sdlc.md` line 371):
> 6. **PR merge gate**: single rollup `ai-sdlc/pr-ready` (`.github/workflows/ai-sdlc-gate.yml`, re-actors/alls-green pattern), aggregating CI + reviews + attestation. Adopter promise: one required check covers everything.

**Auto-merge workflow** (CLAUDE.md PRs section):
> `auto-enable-auto-merge.yml` sets `--auto` on same-repo PRs (no method flag — the merge-queue ruleset on `main` enforces its configured strategy and overrides any flag passed by the workflow). Currently the queue is SQUASH so PRs land as one commit on main; if the queue's strategy is ever flipped in repo settings, no workflow change is needed. Setting `--auto` is NOT merging.

**Step 11 / Step 13** in `commands/execute.md`: PR opens as draft, reviewers + attestation run while draft, `gh pr ready` flips to ready_for_review which triggers CI once on the signed state — feeding into the rollup.

**Workflows feeding the rollup** (`.github/workflows/`): 17 workflows including ci, verify-attestation, ai-sdlc-review, dor-ingress, auto-rebase, fix-ci, sa-feedback. Each posts its own status check; `ai-sdlc-gate.yml` rolls them all up.

## Pattern Description

The framework consolidates all per-workflow status checks into a **single required check** — `ai-sdlc/pr-ready` — produced by `.github/workflows/ai-sdlc-gate.yml` using the [re-actors/alls-green](https://github.com/re-actors/alls-green) pattern. Implications:

1. **Adopter promise**: branch protection on `main` requires **only one check** (`ai-sdlc/pr-ready`); the rollup workflow ensures it only succeeds when every constituent check passes
2. **Aggregation**: CI build/test + ai-sdlc-review + verify-attestation + coverage + lint + format + … all roll up into the single check
3. **Resilience**: a new workflow can be added without modifying branch protection — it just becomes another constituent of the rollup
4. **Queue strategy independence**: `auto-enable-auto-merge.yml` sets `--auto` without a method flag; the merge-queue ruleset enforces the strategy (currently SQUASH); flipping strategy requires no workflow change
5. **One CI run per PR** (AISDLC-218): the PR opens as draft, all reviewers + attestation sign while draft, `gh pr ready` flips it once, CI fires exactly once on the fully-signed state

The pattern is paired with the **draft-flip discipline** of Steps 11-13: opening as draft keeps `ready_for_review`-gated workflows from firing on intermediate states. The final `gh pr ready` triggers everything once.

## Underlying Theory

The framework's belief: **branch protection should be a stable contract, not a fragile per-workflow tangle.** Three motivating concerns:

1. **Branch protection drift**: most projects accumulate required checks over time, then forget to remove them when workflows are renamed/retired. The rollup makes branch protection a *fixed* contract that survives workflow churn.

2. **Adopter onboarding**: a framework that requires 8 status checks is hard to adopt. The rollup says "one check covers everything" — operators add `ai-sdlc/pr-ready` as required and forget about the rest.

3. **CI economy** (AISDLC-218): the draft-flip discipline minimises CI runs per PR. Opening as draft + flipping once + rolling up into one check means CI fires once, not multiple times across status updates.

The merge-queue strategy independence is a side benefit: because the rollup doesn't care how the queue merges (squash vs. rebase vs. merge-commit), operators can flip strategies without touching workflows. The framework's auto-merge workflow explicitly avoids the `--merge | --rebase | --squash` method flag for this reason.

## Mechanism

### Structure

```
Workflows in .github/workflows/:
  ci.yml                          # build, test, lint, format, coverage
  ai-sdlc-review.yml              # CI-side reviewer fallback
  verify-attestation.yml          # DSSE envelope verification
  ai-sdlc-route.yml               # routing for issue → DoR ingress
  dor-ingress.yml                 # DoR evaluation on PR open
  ai-sdlc-triage.yml              # triage scoring on new issues
  auto-rebase.yml                 # auto-rebase stale PRs
  auto-enable-auto-merge.yml      # set --auto on same-repo PRs
  fix-ci.yml                      # fix CI on demand
  merge-queue-passthrough.yml     # rules for merge queue
  verify-mcp-bundle.yml           # bundle integrity check
  ai-sdlc.yml                     # top-level orchestration
  release.yml                     # release-please coordination
  ai-sdlc-admit.yml               # admission scoring
  sa-feedback.yml                 # SA scoring feedback persistence
  ai-sdlc-slack-issue.yml         # Slack notifications
  ai-sdlc-gate.yml                # ← THE ROLLUP

ai-sdlc-gate.yml uses re-actors/alls-green:
  Inputs: list of constituent job IDs from all required workflows
  Logic: alls-green succeeds only if every input succeeded
  Output: posts status check `ai-sdlc/pr-ready: success | failure`

Branch protection on main:
  Required status checks: [ai-sdlc/pr-ready]   ← ONLY ONE ENTRY

When a new workflow is added:
  Add its job ID to ai-sdlc-gate.yml's alls-green inputs
  Branch protection stays unchanged
```

### Enforcement

- `ai-sdlc-gate.yml` is the single source-of-truth for "what must pass"
- Adopter operators set up branch protection with just `ai-sdlc/pr-ready`
- The draft-flip discipline (Steps 11-13) ensures the rollup runs against the fully-signed state
- `auto-enable-auto-merge.yml` does not set a method flag; merge-queue ruleset enforces strategy
- The `.github/workflows/__tests__/` directory holds workflow YAML tests (the framework tests its own workflows)
- Operator runbook `docs/operations/quality-gate.md` documents archetype gating, cutover, rollback

### Variations

- **Hard-mandatory gate**: the rollup must pass for merge
- **Soft-mandatory gate**: `quality-gate.yaml` defines per-gate enforcement; `maintainer` role can override soft-mandatory
- **Advisory gate**: surfaces findings without blocking merge
- **Squash vs. rebase queue strategy**: flippable in repo settings without touching workflows

## Cross-References

### Relies On Assumptions
- Branch protection's "required status checks" list is fragile in practice
- `alls-green` pattern is a reliable rollup mechanism
- Workflow churn is expected; branch protection churn is not
- Adopters benefit from a one-line branch protection setup

### Protected By Interceptions
- The rollup itself is the structural enforcement
- Workflow tests in `.github/workflows/__tests__/` catch regressions in CI configuration
- The draft-flip discipline ensures the rollup runs against the right SHA

### Composes With Patterns
- `ai-sdlc--behavioral--one-ci-run-per-pr-via-draft-flip`
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate`
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource` (quality-gate.yaml)
- `ai-sdlc--organizational--auto-merge-strategy-independence`

### Instances Across Frameworks
- **Spec Kit** does not have a comparable rollup pattern
- **OpenSpec** has a CLI-based status surface, no GitHub-native rollup
- **PRD-Taskmaster** has no GitHub-native merge gate at this level
- **BMAD** has no comparable pattern
- AI-SDLC's rollup-as-single-required-check is a distinctive contribution

### Theory Linkage
Serves **quality-theory** (process-correct via aggregated verification): the rollup is the framework's "one check, all gates" promise. Also serves **autonomy-theory** (graduated-autonomy operational form): the rollup is the structural boundary between agent autonomy and human merge approval — the agent can produce a PR that satisfies the rollup, but the merge itself is still a separate operator action.

## Economic Attributes
- **Cost Tier**: low (one workflow file; constituent workflows do the actual work)
- **When to Skip**: docs-only PRs bypass via `paths-ignore` short-circuits
- **Tradeoff**: gains stable branch protection + workflow churn safety at the cost of one extra workflow file (`ai-sdlc-gate.yml`) to maintain
