# Interception: Long-Running PR — Park Worker After 2 Hours

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Worker-slot starvation — a PR has been queued for >2h without merge OR rejection; the worker that opened it remains attached, blocking the orchestrator from picking up new tasks
- **Delivery Mechanism**: `long-running-pr.ts` handler with `LONG_RUNNING_PR_THRESHOLD_MS = 2 * 60 * 60 * 1000` + parking semantics
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: pipeline-cli/src/orchestrator/playbook/handlers/long-running-pr.ts
- **Lines**: 1-55
- **Quote**:
> Detection: a worker's PR has been open + queued for >2h without merge
> OR rejection. ...
> Remediation: park the worker — release the worktree, the PR continues
> independently; orchestrator picks the next task. Per RFC §13 Q6
> resolution: NO auto-rebase, NO escalation timer. Just release the slot
> + emit `WorkerParked`.

## The Interception

### Trigger
The orchestrator's per-tick PR poll reports a worker's PR age >= 2 hours AND the PR URL exists. The handler's `detect()` returns true.

### Remediation
Park the worker:
1. Release the worktree (the PR continues to exist independently).
2. Free the worker slot.
3. Emit `WorkerParked` event.

Notably, the handler does NOT label the PR `needs-human-attention` — parking is "we decided not to wait," not "this PR is broken." The PR is still legitimately mergeable; the operator decides whether to merge or close it.

### Mechanism
Per-handler TS file with explicit threshold constant. Reads `ctx.failure.prAgeMs` populated by the orchestrator's PR poll. On match: emit `WorkerParked`, return `nextState: 'PARKED'`. The `escalate()` method is overridden to log without labeling — distinct from other handlers' default escalation.

## Failure Mode Analysis

### What Goes Wrong Without This
A PR is opened, reviewers approve, but the merge queue is congested and the PR sits for 4 hours. The worker that opened it remains attached for 4 hours, blocking new task dispatch. Orchestrator throughput drops.

### How Common Is This Failure
Common during high-traffic periods. The 2-hour threshold is calibrated to be longer than typical merge-queue processing but short enough that worker slots aren't held excessively.

### Model Specificity
N/A.

## Layering

### Layer Depth
First-order architectural countermeasure with explicit semantics distinct from other handlers. Layered with:
- The PR is NOT labeled `needs-human-attention` (it's not broken).
- The `WorkerParked` event is the audit trail.
- The PR continues independently; no auto-action.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent pattern
- `ai-sdlc--attention-director--frontier-annotates-non-dispatchable` — operator visibility

### Guards Pattern
Guards the worker-slot-throughput invariant. Reinforces the distinction between "PR is broken" (escalate) and "PR is slow" (park).

### Based On Assumption
Worker slots are scarce; PRs can be patient. The framework chooses to release the worker rather than block waiting for the PR.

## Effectiveness

### Evidence of Effectiveness
- Per-handler test coverage.
- Explicit distinction in the `escalate()` method (no PR labeling).
- 2-hour threshold is configurable.

### Potential Weaknesses
- Threshold is fixed at 2 hours; some operational environments need shorter or longer.
- Parking abandons the PR's context — the worker can't resume to fix CI failures that surface later.

### Comparable Approaches
No analogous pattern in other analyzed frameworks. AI-SDLC's distinction is the *separate* parking semantics distinct from escalation.

## Theory Linkage

Supports **economic-theory** at the worker-allocation level: worker slots are economically scarce, PRs are not. Supports **error-theory** at the architectural level: long-running PRs aren't a failure, they're a resource-allocation decision.
