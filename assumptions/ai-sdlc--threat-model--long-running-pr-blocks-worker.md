# Assumption: A PR Pending >2h Is a Stuck Worker, Not Slow Progress

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/orchestrator-failure-patterns.yaml`
- **Lines**: 50-53
- **Quote**:
> - mode: LongRunningPRBlocksWorker
>   budget: 1
>   escalateImmediately: false
>   description: "Worker's PR open + queued for >2h without merge OR rejection. Park worker; release worktree; emit WorkerParked."

### Supporting Evidence
- **File**: `pipeline-cli/src/orchestrator/playbook/handlers/` — per framework report, ships one handler per failure-pattern entry, including this one.

- The framework's autonomous-orchestrator pattern (RFC-0015) bounds worker concurrency and treats stuck workers as a cascade source.

## The Assumption

AI-SDLC models any PR that has been open + queued for >2 hours without resolution as a *worker liveness failure*, not as legitimate slow progress. The remediation is to park the worker, release its worktree, and emit a `WorkerParked` event. The framework rejects the interpretation "it's just slow; wait longer" — 2 hours is the cap.

## Why This Is an Assumption

The 2-hour threshold is a *calibrated bet* about the framework's typical task profile. Different task profiles would warrant different thresholds: a 5-minute typo fix should park at 30 minutes; a 12-hour epic implementation might legitimately take 4 hours. AI-SDLC pins one threshold globally. The framework's reasoning: the autonomous orchestrator is engineered to dispatch small, well-specified tasks (the cost-asymmetry argument's whole point), so any task exceeding 2h is more likely stuck than progressing. This is `strong-default` because the threshold could be tuned per-task (the failure-pattern catalogue is per-project overridable) but is hardcoded in the default catalogue.

## Implications

- The orchestrator monitors every dispatched task for PR-state convergence; >2h without merge or rejection triggers `LongRunningPRBlocksWorker`.
- The handler parks the worker (frees its worktree, emits `WorkerParked`) so the pool isn't blocked.
- The cap interacts with the worktree mutex and dispatch concurrency limits — stuck workers don't accumulate indefinitely.
- The `budget: 1` means one park per worker; on the next observation interval, the orchestrator can re-dispatch a fresh worker for the same task if other gates pass.
- `escalateImmediately: false` means this isn't an instant-escalate — the orchestrator handles it autonomously the first time.

## Dependencies and Conflicts

### Depends On
- Task profiles matching the framework's "small, well-specified" assumption.
- PR state being observable via the GitHub API.

### Conflicts With
- Adopter use-cases with intentionally long-running tasks (large refactors, multi-week features).
- Frameworks that prefer infinite patience over forced parking.

### Related Patterns
- Time-bounded-liveness pattern (every worker has a wall-clock budget).
- Park-and-release pattern (free resources rather than keep waiting).
- Per-project override pattern (the failure-pattern YAML can be customised).

### Related Interceptions
- The 2-hour threshold is itself an interception against stuck workers consuming the worktree pool.
- `WorkerParked` event emission is an attention-director for the operator.

### Theory Linkage
Linked to the **threat-model** (cascade-model): stuck workers are modelled as a cascade source (they hold worktrees, block dispatch, accumulate). Linked to the **economic theory**: the framework bounds the cost of liveness failures by trading "patience" for "free up the resource."
