# Pattern: Failure-Pattern Playbook State Machine

## Metadata
- **Framework**: AI-SDLC (RFC-0015 Phase 2)
- **Domain**: organizational
- **Pattern Type**: parallel-safety (with iterative-refinement + recovery components)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/orchestrator/playbook/playbook-runner.ts
- **Lines**: 1-30
- **Quote**:
> Playbook runner (RFC-0015 Phase 2 / AISDLC-169.2).
>
> Given a `WorkerContext` (failure signal + worker metadata), walks the registry in priority order, dispatches the first matching handler, runs the remediation up to `budget` attempts, and returns a `PlaybookResult` describing what happened. The runner is the orchestrator-loop's single failure-handling entry point — `loop.ts` delegates here instead of jumping straight to the Phase 1 `UnknownFailureMode` escalation.
>
> The runner enforces RFC §13 Q4 by virtue of structure:
>   - Each `WorkerContext` is per-worker; no shared state crosses runner invocations.
>   - Handler `remediate()` calls run sequentially within a single worker but multiple workers can each have their own runner instance executing concurrently.
>   - The runner never mutates the catalogue or registry — both are readonly inputs.

### Additional Occurrences

**Failure catalogue** (`.ai-sdlc/orchestrator-failure-patterns.yaml`): 9 named modes with `budget` + `escalateImmediately` + `description`. Schema-validated at orchestrator startup.

**Registry** (`playbook/registry.ts`): handler precedence — more-specific detections preempt more-general ones:
> Higher-precedence modes (explicit shape signals like `SecretScanBlocked`) are listed before broader ones (`VerificationFailure`) so a more-specific detection always preempts a more-general one.

**Worker state machine** (`playbook/state-machine.ts`):
> One `WorkerStateTracker` per dispatched worker. Records every transition as a `WorkerStateTransitionEvent` … and persists the worker's current state + a bounded transition history to `$ARTIFACTS_DIR/_orchestrator/workers/<worker-id>.state.json` for forensics + the future `cli-status --orchestrator` view.

**Handler files** (`playbook/handlers/`): one file per pattern (`secret-scan-blocked.ts`, `push-race.ts`, `rebase-conflict.ts`, `verification-failure.ts`, `reviewer-major-or-critical.ts`, `env-hook-failure.ts`, `attestation-verify-mismatch.ts`, `long-running-pr.ts`, `stacked-pr-base-squashed.ts`).

**Schema enforcement** (`.ai-sdlc/schemas/orchestrator-failure-patterns.v1.schema.json`): unknown keys = orchestrator refuses to start (Q9 strict).

## Pattern Description

When a dispatched worker fails (PR push rejected, rebase conflict, verification failure, reviewer-flagged critical), the orchestrator routes the failure through a **playbook** — a registry of named handlers, each owning one failure mode. The flow:

1. **Detect**: the orchestrator probes the failure signal (stderr text, gh API state, hook output) and tries each handler's `detect(ctx)` in registry order
2. **Match**: the first handler to claim the failure wins; precedence is explicit (specific patterns before general)
3. **Remediate**: the matched handler runs its remediation (sleep + retry, re-spawn dev with feedback, invoke `/ai-sdlc rebase`, etc.) up to its `budget` attempts
4. **State track**: each worker has its own `WorkerStateTracker` recording every state transition (`DEV_RUNNING → REVIEW_RUNNING → REMEDIATING → DEV_RUNNING → ...`) with full event history
5. **Escalate on budget exceeded**: if remediation exhausts budget, the runner calls the injected `EscalateFn` which tags the PR with `needs-human-attention` and emits `WorkerParked`

The 9 failure modes (from `.ai-sdlc/orchestrator-failure-patterns.yaml`):

| Mode | Budget | Action |
|------|--------|--------|
| `SecretScanBlocked` | 2 | Reformat literal secrets, recommit |
| `PushRaceWithMergeQueue` | 3 | Sleep 60s, retry push |
| `RebaseConflict` | 1 | Invoke `/ai-sdlc rebase` |
| `VerificationFailure` | 2 | Re-spawn dev with stderr feedback |
| `ReviewerMajorOrCritical` | 2 | Re-spawn dev with combined reviewer feedback |
| `EnvHookFailure` | 1 | Retry with --no-verify only if data-only |
| `AttestationVerifyMismatch` | 1 | Re-sign per AISDLC-102 |
| `LongRunningPRBlocksWorker` | 1 | Park worker, release worktree |
| `StackedPRBaseSquashed` | 1 | rebase --reapply-cherry-picks, force-push |

## Underlying Theory

The framework's belief: **autonomous orchestrators encounter a small, enumerable set of recurring failures, and each failure deserves a named handler with a per-mode retry budget rather than a generic "retry N times" loop.** Three theory components:

1. **Failure ontology**: the 9 modes are the framework's enumeration of "what actually breaks in practice" — surfaced from operating the orchestrator against the dogfood project. The named-failure approach makes the playbook auditable: an operator can ask "how did this PR get parked?" and trace it to a specific mode's budget exhaustion.

2. **Per-mode budget**: each failure has a different cost profile. Push-races are cheap to retry (3 attempts, sleep); env hook failures are configuration issues (1 attempt, then escalate). Bundling them under a generic budget would either over-retry expensive cases or under-retry recoverable ones.

3. **Worker isolation**: each worker has its own state tracker. Multiple workers can be remediating concurrently without sharing state. The framework explicitly notes this enforces RFC §13 Q4 "by virtue of structure" — no locks, no shared state, by-construction concurrency-safety.

The state tracker's persistence is **forensic only** — per RFC §13 Q2, startup re-derives state from the frontier + git + gh, not from the persisted file. This decision keeps the playbook idempotent on restart.

## Mechanism

### Structure

```
Worker dispatched → WorkerStateTracker created (state: DEV_RUNNING)

On failure:
  loop.ts catches exception or fail signal
  Construct WorkerContext { failureSignal, workerId, taskId, ... }
  runPlaybook(ctx, opts):
    assertRegistryConsistency()      # belt + braces
    For handler in PLAYBOOK_HANDLERS:
      if handler.detect(ctx):
        matched = handler
        break

    if !matched:
      return { outcome: 'unknown' }   # falls through to UnknownFailureMode

    transitioned to REMEDIATING_<mode>

    For attempt in 1..budget:
      result = await handler.remediate(ctx, deps)
      if result.recovered:
        transitioned to DEV_RUNNING / DONE
        return { outcome: 'recovered' }
    # budget exceeded
    escalate(ctx, reason)            # tag PR with needs-human-attention
    transitioned to PARKED
    return { outcome: 'escalated' }
```

### Enforcement

- `.ai-sdlc/orchestrator-failure-patterns.yaml` is schema-validated at orchestrator startup
- Schema is strict — unknown keys cause orchestrator refusal (Q9)
- `assertRegistryConsistency()` runs at every playbook invocation to catch handler/catalogue desync
- Each handler is in its own file with colocated tests in `playbook/handlers.test.ts`
- The state tracker persists snapshots to `$ARTIFACTS_DIR/_orchestrator/workers/<worker-id>.state.json` for forensics
- The runner never mutates inputs (catalogue + registry are readonly), structurally preventing handler side-effect on state
- The `EscalateFn` is injected so the orchestrator's loop and the playbook share one escalation path

### Variations

- **Mode-specific budgets**: each handler reads `budgets[handler.mode] ?? handler.budget` — YAML overrides win
- **`escalateImmediately: true`**: skip the remediation loop, go straight to `needs-human-attention` (useful for secret scans where retry doesn't help)
- **Per-mode escalate override**: `LongRunningPRBlocksWorker` parks without tagging the PR (operator-friendly mode)
- **Unknown failure fallthrough**: when no handler claims the failure, the loop emits `UnknownFailureMode` and escalates via the Phase 1 catch-all

## Cross-References

### Relies On Assumptions
- Failures are enumerable as a small set of named modes
- Each mode has a stable retry profile
- Worker isolation (per-tracker state) is sufficient for parallel-safety
- Specific failure signatures (regex matches, error strings) reliably distinguish modes

### Protected By Interceptions
- Schema validation at startup
- `assertRegistryConsistency()` per-invocation
- The state tracker's bounded history (cap at 64 transitions) prevents unbounded growth
- The persistence-failure path is silent (forensic-only); in-memory state is authoritative

### Composes With Patterns
- `ai-sdlc--behavioral--three-attempt-iteration-cap` (per-mode budgets are the playbook's caps)
- `ai-sdlc--organizational--orchestrator-reconciliation-loop`
- `ai-sdlc--organizational--needs-human-attention-as-graceful-exit`
- `ai-sdlc--organizational--events-jsonl-audit-trail`

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--halt-condition-escalation.md` — 3-failure halt, less granular than per-mode budgets
- **PRD-Taskmaster** has bounded autofix retry but not a named-failure playbook
- **OpenSpec** has no comparable failure-mode playbook
- **Claude Code** has obstacle root-cause recovery but not autonomous-loop scoped
- AI-SDLC is the most elaborate failure-pattern playbook in the analyzed KB

### Theory Linkage
Serves **error-theory** (architectural side): the framework names its failures, budgets them, and routes them through structured handlers. Also serves **autonomy-theory** (graduated-autonomy): the playbook is the agent's autonomy ceiling for failure recovery; budget exhaustion is where the human takes over.

## Economic Attributes
- **Cost Tier**: high (per-mode remediation may include LLM re-spawns; budget × retry × LLM call)
- **When to Skip**: `escalateImmediately: true` skips the remediation loop entirely
- **Tradeoff**: gains automated failure recovery for the common cases at the cost of carefully calibrating each mode's budget (mis-calibration leads to over-retry or premature escalation)
