# Interception: PushRaceWithMergeQueue Handler (Budget 3 + Sleep 60s)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Concurrent push rejection from merge-queue serialisation — worker's push hits the protected-branch rule while the merge queue is processing a sibling commit, GitHub returns "protected branch hook declined" + "queued for merging"
- **Delivery Mechanism**: declarative handler in `orchestrator-failure-patterns.yaml` + `push-race.ts` handler implementation
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 26-29
- **Quote**:
> - mode: PushRaceWithMergeQueue
>   budget: 3
>   escalateImmediately: false
>   description: 'git push rejected with `protected branch hook declined` + `queued for merging`. Sleep 60s and retry push.'

## The Interception

### Trigger
A push failure whose stderr matches both `protected branch hook declined` and `queued for merging`. The handler's `detect()` predicate fires.

### Redirect
Sleep 60s, then re-attempt push. Up to 3 attempts. After budget exhaustion, escalate to `needs-human-attention`.

### Mechanism
Per-mode handler (`pipeline-cli/src/orchestrator/playbook/handlers/push-race.ts`) implements `detect()` matching the two stderr substrings and `remediate()` performing the sleep+retry. The 60s value is chosen empirically to be longer than typical merge-queue processing time.

## Failure Mode Analysis

### What Goes Wrong Without This
Worker push fails. Without a handler the worker would either retry immediately (likely re-fail because the queue is still processing) or escalate (operator intervention for what's actually a transient race). 60s sleep absorbs the typical queue processing window.

### How Common Is This Failure
Common during high-traffic periods when multiple PRs are being queued for merge. Provenance: the framework explicitly anticipates this from the merge-queue serialisation behavior.

### Model Specificity
N/A.

## Layering

### Layer Depth
First-order with budget. Layered with the general orchestrator-budget-per-mode pattern.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent pattern
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — the `--force-with-lease` lease check is a related defense

### Guards Pattern
Guards the parallel-safety pattern at the push tip. Reinforces the transient-vs-permanent failure distinction.

### Based On Assumption
Merge-queue races are transient; bounded backoff resolves most cases. Budget of 3 covers the typical re-queue cycle.

## Effectiveness

### Evidence of Effectiveness
- Per-handler test at `handlers/push-race.ts.test.ts` (implied by handler tests).
- 60s sleep value tuned to typical queue processing time.

### Potential Weaknesses
- Sleep is fixed; some queues may take longer.
- Doesn't distinguish queue-busy from a genuine protected-branch refusal (e.g., direct push to main).

### Comparable Approaches
Standard transient-retry pattern. AI-SDLC's distinction is the per-mode budget treatment.

## Theory Linkage

Supports **error-theory** in the architectural direction: transient failures are handled by structural retry, not by agent judgment.
