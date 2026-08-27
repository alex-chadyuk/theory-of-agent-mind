# Interception: StackedPRBaseSquashed — Cherry-Pick Reapply Handler

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Stacked-PR dirty state after base squash-merged — when a PR is stacked on another and the base merges via squash/rebase strategy, the stacked PR's `mergeStateStatus` flips to DIRTY, and the worker must re-base by reapplying its commits as cherry-picks against the new merge-base
- **Delivery Mechanism**: orchestrator-failure-patterns.yaml `StackedPRBaseSquashed` mode with budget=1 + cherry-pick rebase + `--reapply-cherry-picks` flag
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 54-58
- **Quote**:
> - mode: StackedPRBaseSquashed
>   budget: 1
>   escalateImmediately: false
>   description: "Previously-opened PR's mergeStateStatus flips to DIRTY AND base PR was merged via squash/rebase strategy. git fetch origin main && git rebase --reapply-cherry-picks; force-push."

## The Interception

### Trigger
The orchestrator's PR-state poll detects `mergeStateStatus: DIRTY` on a worker's PR. The detection logic confirms the base PR was merged via squash/rebase (the SHAs the stack was built on no longer exist on `main`).

### Redirect
Run `git fetch origin main && git rebase --reapply-cherry-picks`. The `--reapply-cherry-picks` flag tells git to recognise that some commits in the stack are now equivalent to commits on main (because squash flattened them) and to drop them or re-apply as needed. Then force-push with lease.

### Mechanism
Per-handler implementation in `pipeline-cli/src/orchestrator/playbook/handlers/stacked-pr-base-squashed.ts`. Detection logic parses `mergeStateStatus`. Remediation invokes git commands.

## Failure Mode Analysis

### What Goes Wrong Without This
Stacked PR's commits were `[base-commit-1, base-commit-2, my-commit-1, my-commit-2]`. The base PR squash-merged → `main` now has `[squashed-base]`. Stacked PR's `[base-commit-1, base-commit-2]` are no longer on `main`. Without `--reapply-cherry-picks`, `git rebase origin/main` tries to replay `base-commit-1, base-commit-2, my-commit-1, my-commit-2` onto the new tip, which conflicts because the base commits are already represented (in squashed form) on `main`.

`--reapply-cherry-picks` detects the equivalence and skips/applies as needed.

### How Common Is This Failure
Common with stacked-PR workflows + squash-merge strategy. The framework anticipates this combination.

### Model Specificity
N/A.

## Layering

### Layer Depth
First-order failure-mode handler. Layered with the orchestrator-budget-per-mode pattern.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — sibling rebase handler

### Guards Pattern
Guards the stacked-PR workflow under squash-merge. Reinforces the framework's robustness to specific git workflow combinations.

### Based On Assumption
Stack + squash is a legitimate operational pattern that must be supported automatically.

## Effectiveness

### Evidence of Effectiveness
- Explicit pattern entry in YAML.
- Per-handler implementation.
- Use of `--reapply-cherry-picks` (the correct git tool for this scenario).

### Potential Weaknesses
- Budget=1: one attempt only. If the cherry-pick fails, escalate.
- Detection relies on `mergeStateStatus` polling, which has a lag.

### Comparable Approaches
Unique. Most frameworks don't handle stacked-PR + squash combination automatically.

## Theory Linkage

Supports **error-theory** at the architectural level: specific failure modes get specific handlers, not generic retry.
