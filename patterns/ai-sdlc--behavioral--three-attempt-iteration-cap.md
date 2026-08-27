# Pattern: Three-Attempt Iteration Cap with Escalation

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: escalation (with recovery component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 76, 233-243
- **Quote**:
> 3. **rebase** — Loop bounded at **3 attempts**. On clean rebase, break. On conflict, attempt mechanical resolution per the rules below; if a rule cannot apply, abort and escalate.
>
> ### Escalation 4 — Iteration cap exceeded
>
> 3 rebase attempts and main is still moving faster than you can rebase (each attempt finishes only to find a new sibling commit landed on main). This usually signals a high-traffic period; the operator should retry later or coordinate with the sibling-PR authors.
>
> **Action:** abort, return:
> ```
> escalationReason: "iteration-cap-exceeded: 3 rebase attempts could not converge"
> ```

### Additional Occurrences

**Step 9 review-iteration cap** (`commands/execute.md` lines 571-587):
> Track iteration count starting at 1 (the first developer pass already ran). While `iteration_count < 2` AND there are still critical/major findings: …
> After the loop, if there are STILL critical/major findings, do NOT abort. Open the PR anyway with the `[needs-human-attention]` flag in the body so the human can take it from there.

**Step 10.5 rebase loop** (`commands/execute.md` lines 627-640):
> ```bash
> REBASE_ATTEMPTS=0
> REBASE_OK=0
> while [ "$REBASE_ATTEMPTS" -lt 3 ]; do
>   REBASE_ATTEMPTS=$((REBASE_ATTEMPTS + 1))
>   if git rebase origin/main; then
>     REBASE_OK=1
>     break
>   fi
>   ...
> done
> ```

**Step 11a push loop** (`commands/execute.md` lines 847-860): capped at 2 attempts (first push triggers attestation chore + exit 1, second is idempotent — any 3rd attempt is a real failure).

**Failure-pattern budgets** (`.ai-sdlc/orchestrator-failure-patterns.yaml`): each named failure carries a per-mode `budget` — `RebaseConflict: 1`, `VerificationFailure: 2`, `ReviewerMajorOrCritical: 2`, `PushRaceWithMergeQueue: 3`, `SecretScanBlocked: 2`, `EnvHookFailure: 1`, `AttestationVerifyMismatch: 1`, `LongRunningPRBlocksWorker: 1`, `StackedPRBaseSquashed: 1`. The orchestrator's playbook-runner walks each handler up to `budget` attempts before escalating.

**Developer JSON retry** (parse-dev-return): one retry on JSON contract violation; second prose return is a real failure.

## Pattern Description

For every loop the framework runs — rebase attempts, review iterations, push retries, failure-mode remediation — there is a named, hard-coded iteration cap with an explicit escalation behaviour when the cap is exceeded. Caps are typically small (1, 2, or 3) and chosen to bound the worst-case cost:

| Loop | Cap | Failure on exceed |
|------|-----|-------------------|
| Rebase-resolver attempts | 3 | `outcome: escalated`, `escalationReason: iteration-cap-exceeded` |
| Step 9 review iterations | 2 (after initial) | Ship PR with `[needs-human-attention]` flag |
| Step 11a push attempts | 2 | Print last exit code + abort |
| Step 10.5 rebase loop | 3 | `outcome: aborted (rebase-loop)` |
| Developer JSON retry | 1 | `outcome: developer-json-contract-violated` |
| Failure-pattern playbook | per-mode budget (1-3) | Escalation hook + `needs-human-attention` PR label |
| Stuck candidate (orchestrator) | 5 ticks | `OrchestratorStuckCandidate` event |

The pattern is uniform: every loop has (a) a counter, (b) a cap, (c) a deterministic escalation behaviour with named reason, (d) preservation of the partial state for human inspection.

## Underlying Theory

The framework's belief: **autonomous loops without iteration caps either run forever (cost blow-up) or "succeed" with a result that no longer reflects the original task (silent drift).** Both failure modes are worse than escalating to a human with the partial state preserved.

Three reasons the caps are small:

1. **Worst-case-cost ceiling**: 3 attempts × 1 LLM call each is a bounded spend. Without a cap, an oscillating loop can burn a session's context window or an API budget.
2. **Drift signal**: if a loop hits its cap, the underlying assumption (main has stopped moving, the developer can fix the finding, prose can be re-emitted as JSON) is being violated — escalation is the right response, not retry.
3. **Recoverable state**: each cap has a documented `outcome: escalated` envelope that preserves enough context (the conflict files, the failing reviewer findings, the prose attempt) for a human to resume cheaply.

The failure-pattern playbook's per-mode budgets (`PushRaceWithMergeQueue: 3` vs `EnvHookFailure: 1`) reflect a cost model: push-races are recoverable with a sleep + retry (cheap to attempt), env hook failures are configuration issues (more attempts won't help).

## Mechanism

### Structure

```
counter = 0
while counter < CAP:
  counter++
  attempt the operation
  if success:
    break
  capture per-attempt context (conflicts, findings, error)

if counter >= CAP:
  emit escalation envelope:
    outcome: 'escalated' | 'aborted' | 'needs-human-attention'
    reason: <named enum value>
    notes: <preserved context for human inspection>
```

The escalation reasons are themselves a small enum, e.g., for `rebase-resolver`:
- `modify-vs-delete <path> deleted by <commit-sha-on-main>`
- `semantic-conflict <path>: both branches modified lines <N-M>`
- `verification-failed <stage>: <first-error-line>`
- `iteration-cap-exceeded`
- `push-rejected`

### Enforcement

- Caps are hard-coded as constants in agent prompts and `pipeline-cli` source
- The `.ai-sdlc/orchestrator-failure-patterns.yaml` is schema-validated at orchestrator startup; unknown keys = orchestrator refuses to start (Q9 strict mode)
- The escalation envelope shape is documented in each agent's return schema
- The `needs-human-attention` PR label is set by the orchestrator's `EscalateFn` hook on cap exhaustion, making the escalation visible in the GitHub UI

### Variations

- **Mechanical retries** (push race, secret scan): higher budget, sleep + retry
- **Semantic failures** (verification, reviewer findings): lower budget, escalate fast
- **Single-retry** (developer JSON, env hook): one shot at recovery, then escalate
- **No-retry-just-park** (long-running PR): immediate escalation with `WorkerParked` event

## Cross-References

### Relies On Assumptions
- Loops without caps either oscillate or silently drift
- The cap is calibratable per-failure-mode based on cost model
- Preserved partial state is more valuable than running to "success"
- Humans can resume from an escalation envelope cheaply

### Protected By Interceptions
- The schema validator on `orchestrator-failure-patterns.yaml` refuses startup on unknown keys, preventing budget tampering
- The escalation envelope's named `reason` enum prevents "escalated for some reason" non-actionable output
- The `needs-human-attention` label is the GitHub-visible flag the orchestrator sets on cap exhaustion

### Composes With Patterns
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` (mechanical cases get the cap, semantic always escalate first)
- `ai-sdlc--organizational--failure-pattern-playbook-state-machine`
- `ai-sdlc--organizational--needs-human-attention-as-graceful-exit`
- `ai-sdlc--behavioral--anti-rationalization-pre-rebuttal` ("when in doubt: escalate")

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--halt-condition-escalation.md` — 3-failure HALT pattern; AI-SDLC's caps are more granular and per-failure-mode
- **PRD-Taskmaster** `prd-taskmaster--economic--bounded-autofix-retry-once-skip.md` — single retry then skip; AI-SDLC has heterogeneous caps
- **OpenSpec** doesn't have an explicit cap on its autonomous flows
- **Claude Code** has no iteration cap (interactive, user-controlled)

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy): the cap is the boundary between "agent owns this" and "human owns this"; the cap's *size* is calibrated to the failure mode's cost profile. Also serves **error-theory** (architectural): the cap is the structural defence against unbounded retry oscillation.

## Economic Attributes
- **Cost Tier**: low (counter + branch in code) but the cost of *what's being capped* is high (LLM calls × iterations)
- **When to Skip**: never — every loop has a cap
- **Tradeoff**: gains worst-case-cost ceiling at the cost of false-positive escalations when the cap was too tight
