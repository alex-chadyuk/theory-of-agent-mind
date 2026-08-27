# Pattern: Orchestrator Reconciliation Loop

## Metadata
- **Framework**: AI-SDLC (RFC-0015)
- **Domain**: organizational
- **Pattern Type**: pipeline (with iterative-refinement component)
- **Rigidity**: mandatory (when `AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental` is set)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/orchestrator/loop.ts
- **Lines**: 1-50
- **Quote**:
> Polling driver that reads the dispatch frontier (AISDLC-117 / RFC-0014), runs the three §4.3 admission filters against each candidate, dispatches the survivors via `executePipeline()` (RFC-0012 Tier 2), and escalates unknown failures by tagging the relevant PR with `needs-human-attention` (RFC-0015 §13 Q1 layer A + Q8 catch-all).
>
> What Phase 1 DOES guarantee:
>   1. The loop honors `AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental` — when the flag is unset the loop refuses to start and exits cleanly.
>   2. Every dispatch flows through `executePipeline()` so it inherits the worktree allocation, sentinel write, finalize sequence (idempotent per RFC §13 Q2), and cleanup hook from RFC-0010 / RFC-0012 — no parallel worktree management code.
>   3. Any exception escaping `executePipeline()` is captured, the failing task ID + error is recorded as an `UnknownFailureMode` escalation, and the PR (if one was opened before the throw) is tagged via the injected `EscalateFn`. The loop continues to the next tick — a single bad task never crashes the loop.
>   4. SIGINT / SIGTERM drain the in-flight dispatch and exit cleanly.

### Additional Occurrences

**Tick logic** (`loop.ts` continued):
> Exponential-backoff sleep cadence (Q3 + Q5 resolution): base `tickIntervalSec` doubled per consecutive idle tick, capped at 5min, reset on dispatch OR new-task arrival. Idle reasons distinguished by event type (`OrchestratorIdleNoWork` vs `OrchestratorIdleAllFiltered`).

**Slash command driver** (`commands/orchestrator-tick.md`): the `/ai-sdlc orchestrator-tick` consumer bridge that ScheduleWakeup-loops the tick from inside Claude Code:
> ```
> /ai-sdlc orchestrator-tick
>   ├── 1. Check AI_SDLC_AUTONOMOUS_ORCHESTRATOR is set
>   ├── 2. cli-orchestrator.mjs tick --max-concurrent 1
>   ├── 3. Detect manifest-emitted in tick output
>   ├── 4. Read dispatch-manifest.json
>   ├── 5. Invoke Agent tool with manifest parameters
>   ├── 6. Write result to dispatch-result.json
>   ├── 7. cli-orchestrator.mjs tick (continues pipeline)
>   └── 8. ScheduleWakeup(30s) — OR exit if --once passed
> ```

**Dispatch via spawner** (loop.ts injects `DispatchFn`, `FrontierFn`, `EscalateFn` so unit tests can drive the loop without git/gh/spawner side effects).

**Stuck-candidate tracker**: in-memory counter for candidates that fail admission >5 ticks → emits `OrchestratorStuckCandidate` event.

## Pattern Description

The autonomous orchestrator is a **polling reconciliation loop** that:

1. **Polls the dispatch frontier** every `tickIntervalSec` seconds (exponential-backoff on idle)
2. **Reads the dependency graph** to find tasks ready to dispatch
3. **Runs each candidate through the admission filter chain** (8 filters, short-circuit)
4. **Dispatches the first survivor** via `executePipeline()` (Tier 2)
5. **Catches any exception** as `UnknownFailureMode` + tags PR with `needs-human-attention`
6. **Tracks stuck candidates** (≥5 ticks failing the same filter) and emits `OrchestratorStuckCandidate`
7. **Sleeps** with exponential backoff, resets cadence on dispatch OR new-task arrival
8. **Drains gracefully** on SIGINT/SIGTERM

The loop's invariants:
- **A single bad task never crashes the loop** (Phase 1 guarantee)
- **Every dispatch flows through `executePipeline()`** — no parallel orchestration code paths
- **Every failure routes through the playbook** (Phase 2) before escalating
- **Feature flag gated** — `AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental` is required; unset = orchestrator refuses to start

The `/ai-sdlc orchestrator-tick` slash command is the **inline driver** for the `ClaudeCliInlineSpawner` path: it runs one tick, invokes the Agent tool for the dispatched manifest, writes the result back, runs another tick to continue the pipeline, and schedules the next wakeup. This is how the autonomous loop runs *inside* a Claude Code session (so the Agent tool is available).

## Underlying Theory

The framework's belief: **autonomous LLM-driven SDLC is achievable when the loop's structure is fully deterministic and the LLM's role is bounded to one task's pipeline at a time.** The reconciliation loop is the framework's response to two failure modes:

1. **Long-running LLM sessions drift**: a single Claude Code session running for hours accumulates context noise, gets summarised, loses constraints. The reconciliation loop bounds each task to one pipeline run with its own session-scoped context.

2. **Operator must be the bottleneck → operator must NOT be the bottleneck**: the framework's vision (`VISION.md`) is that 95% of tasks proceed without operator intervention. The loop is the mechanism — it polls the frontier, dispatches admitted tasks, recovers from failures via the playbook, and only escalates the residue.

The pattern's *reconciliation* shape (not workflow shape) is important: the loop reads the dependency graph + the in-flight state + the dor calibration log every tick. It does not maintain its own queue; the source of truth is the artefact graph (backlog files, GitHub state, calibration log). This makes the loop **idempotent on restart** — startup re-derives state from disk + gh.

## Mechanism

### Structure

```
while feature flag is set:
  graph = buildDependencyGraph()
  frontier = sortByEffectivePriority(frontier(graph))

  dispatched = 0
  for candidate in frontier:
    result = runFilterChain(graph, candidate, opts)
    emitFilterTrace(result)

    if !result.passed:
      emit OrchestratorBlockedBy<filter> event
      stuckCounter[candidate]++
      if stuckCounter[candidate] >= 5:
        emit OrchestratorStuckCandidate
      continue

    try:
      stuckCounter[candidate] = 0  # reset on admission
      result = await executePipeline(candidate, spawner)
      emit dispatch result event
      dispatched++
      if dispatched >= maxConcurrent:
        break
    catch (err):
      runPlaybook(err.context, opts)
        ├── recovered → continue
        └── escalated → tag PR with needs-human-attention
                        emit UnknownFailureMode or matched mode

  if dispatched > 0 OR newTaskDetected:
    sleep = tickIntervalSec
  else:
    sleep = min(sleep * 2, 5min)  # exponential backoff
  await sleep

on SIGINT/SIGTERM:
  drain in-flight, exit cleanly
```

### Enforcement

- Feature flag `AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental` gates startup; absence = clean refusal
- Test injection via `DispatchFn`, `FrontierFn`, `EscalateFn` adapters — loop is fully unit-testable
- `executePipeline()` is the single dispatch path; no parallel orchestration code paths
- Schema validation on `orchestrator-failure-patterns.yaml` at startup (refuses to start on violation)
- `chaos.test.ts` is a chaos-test harness in the test suite — adversarial inputs do not crash the loop
- Stuck-candidate counter is in-memory only; restart resets (Phase 1 deliberate scope decision)

### Variations

- **CLI standalone** (`cli-orchestrator.mjs start`): runs the loop in a long-running process
- **Slash-command bridge** (`/ai-sdlc orchestrator-tick`): runs one tick inline in a Claude Code session, then ScheduleWakeups; uses the inline spawner path
- **`--once` mode**: single tick, no ScheduleWakeup (for CI / one-shot operations)
- **`--max-concurrent 1`** (default): one dispatch per tick; can be raised for higher throughput

## Cross-References

### Relies On Assumptions
- The dependency graph + in-flight state can be re-derived from disk every tick
- Polling cadence (seconds) is fast enough that operators don't notice latency
- Exception-catching is sufficient to prevent loop crashes
- Feature flag gating is the right safety net for experimental code

### Protected By Interceptions
- Schema validation refuses startup on malformed config
- The Phase 1 catch-all guarantees a bad task can't crash the loop
- SIGINT/SIGTERM drain prevents in-flight state corruption
- Stuck-candidate events surface oscillating filter failures

### Composes With Patterns
- `ai-sdlc--organizational--admission-filter-chain`
- `ai-sdlc--organizational--failure-pattern-playbook-state-machine`
- `ai-sdlc--organizational--pattern-c-worktree-isolation` (each dispatch operates in its own worktree)
- `ai-sdlc--organizational--feature-flag-gated-experimental`

### Instances Across Frameworks
- **Spec Kit** has hook-and-shell orchestration but not an autonomous reconciliation loop
- **BMAD** is sprint-scoped, not continuously polling
- **PRD-Taskmaster** has no autonomous orchestrator
- **OpenSpec** has CLI-driven flow, not a polling loop
- AI-SDLC's reconciliation loop is unique in the analyzed KB

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy at the extreme): the loop is the operationalisation of "95% of tasks proceed without operator intervention". Also serves **error-theory** (architectural): the loop's invariants (no crash on bad task, idempotent restart, exception-catching) treat unreliability as architectural and engineer around it.

## Economic Attributes
- **Cost Tier**: high (LLM calls per dispatched task; potentially many ticks per hour)
- **When to Skip**: feature flag off → loop refuses to start; manual `/ai-sdlc execute` is the alternative
- **Tradeoff**: gains operator-out-of-the-loop autonomous SDLC at the cost of LLM spend ceiling + careful failure-mode catalogue maintenance
