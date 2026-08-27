# Pattern: Bounded Auto-Fix (Retry Once, Log, Skip)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory (within autonomous execution modes)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md.pre-codify
- **Lines**: 1228-1233
- **Quote**:
> ```
> AUTONOMOUS EXECUTION RULES:
> - Do NOT ask user for input unless critical error
> - If task fails tests: retry once, then log and skip
> - If dependency missing: log and skip
> - Continue until USER-TEST-{N} reached
> - Update execution state after each task
> ```

### Additional Occurrences
- `SKILL.md:285-289` (codified) — Mode 3 rule: "Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks. Only stop when ALL tasks complete." Implies the same fail-soft autonomy posture in compressed form.
- `SKILL.md:266` — Rollback as universal escape: "If user says 'rollback to task X', run `bash .taskmaster/scripts/rollback.sh X`". The user is the auto-fix circuit-breaker reset mechanism.
- `_SCRIPT_ROLLBACK` (embedded in `script.py`, materialized as `.taskmaster/scripts/rollback.sh`) — backs up current state to `rollback-backup-<ts>` branch before destructive `git reset --hard`. The rollback is the controlled fallback path when auto-fix runs out.
- `script.py:cmd_log_progress` — appends per-task entries to `.taskmaster/docs/progress.md` including issues encountered. The "log and skip" rule's logging side is implemented here.
- `_SCRIPT_EXECUTION_STATE` — the state machine that records `current_task`, `current_subtask`, `mode`, `last_updated`, `completed_tasks` so a "skipped" task can be revisited later.

## Pattern Description

PRD-Taskmaster's autonomous execution modes (Sequential, Parallel, Full Autonomous) follow a **bounded auto-fix discipline**: the agent is allowed exactly one retry per failure, after which it logs the failure and skips the task. This is the framework's primary mechanism for keeping autonomous execution from going pathological.

The rule has four parts:

1. **Don't escalate** unless critical: "Do NOT ask user for input unless critical error".
2. **Retry once on test failure**: a single retry buys the most-likely-to-succeed second attempt without unbounded loops.
3. **Skip on dependency miss**: skip immediately, no retry — dependency misses are not transiently fixable.
4. **Log every skip**: the progress log + execution state preserve enough information for human inspection later.

The economic structure: the framework is paying a small **expected-value cost** (some tasks will be skipped that a human could have completed, and some retries will succeed where the first attempt failed) in exchange for a much larger **tail-risk reduction** (no infinite retry loops, no compounding failures across parallel tasks, no untraceable autonomous decisions).

The "retry once" rule is specifically calibrated. The framework implicitly chose `1` rather than `0` (always-skip-on-fail) or `≥2` (multiple retries):

- `0` retries would discard the empirical observation that LLM test failures are often resolved by the agent re-reading the test on a second pass.
- `≥2` retries would risk:
  - Token cost cascades on truly stuck tasks.
  - Retry storms in parallel modes (Mode 2 with up to 3 concurrent, Mode 3 with up to 5).
  - Latent infinite-loop conditions if the failure pattern is persistent.

`1` is the smallest number that captures the "first attempt was distracted, second attempt is focused" benefit without permitting cascading retry costs.

## Underlying Theory

The framework believes **autonomous execution is only safe when failure modes are bounded** — i.e., when the cost of any single task's failure cannot compound into a runaway agent. Three sub-beliefs operate:

1. **LLM failures are often transient**: a test that fails on attempt 1 frequently passes on attempt 2 (different reasoning path, fresh context). One retry captures most of this transient-failure benefit.
2. **LLM failures are also often persistent**: a test that fails twice is unlikely to pass on attempt 3, 4, 5 — additional retries are negative-EV in expectation.
3. **Skipping is recoverable; retrying-forever is not**: a logged-and-skipped task can be revisited by a human after the autonomous run; an infinite retry loop spends tokens, blocks downstream tasks, and produces no value.

The framework's choice to make dependency-miss a *zero-retry* condition (immediate skip) reflects a different belief: dependency misses are **structural**, not transient. If task X depends on task Y and Y is missing, retrying X cannot help. The framework distinguishes test-failure (retry-once) from dependency-miss (skip) because the failure modes have different recovery profiles.

The escape hatch for the "retry once, log, skip" discipline is **user-initiated rollback** ("rollback to task X" — `SKILL.md:266`). The framework places the human in the role of circuit-breaker reset: when auto-fix has accumulated too many skips or has produced a bad checkpoint, the user can rewind to a known-good state. This is the framework's substitute for unbounded auto-fix.

## Mechanism

### Structure

**Per-task auto-fix state machine (Modes 1, 2, 3):**

```
start task t →
  attempt 1: implement + run tests
  if pass: complete + log + commit + tag → next task
  if fail:
    attempt 2: re-read test, retry implementation
    if pass: complete + log (with retry note) → next task
    if fail: log failure + skip + update execution state → next task

if dependency missing for task t:
  log skip (no retry) + update execution state → next task

at any point, if user types "rollback to task X":
  stop work, run rollback.sh X, wait for user
```

**Logging mechanism:**
- `progress.md` entry per task (including skipped) with `Issues: <reason>` field.
- `execution-state.json` records `completed_tasks` array (and implicit "skipped" via absence + log entry).

### Enforcement

- **Rule explicit in autonomous-execution prompt** (`SKILL.md.pre-codify:1228-1233`) — loaded into agent context when an autonomous mode is selected.
- **Compressed in codified version** (`SKILL.md:285-289`) — the rule is implicit in "Continue until USER-TEST-{N} reached" and "Only stop when ALL tasks complete", but the fail-soft posture is preserved.
- **No retry counter API**: there is no `--max-retries` flag in any script. The rule is enforced via prompt instruction, not via mechanical counter. This is consistent with the AI-judgment / script-mechanics split: failure-handling is judgmental.
- **Critical-error escape** ("Do NOT ask user for input unless critical error"): the agent is allowed to escalate when it judges a failure to be critical, but the framework provides no formal definition of "critical".

### Variations

- **Mode 4 (Manual)**: the rule does not apply — the user dispatches each task, so failure handling is per-user-instruction.
- **Mode 3 (Full Autonomous)** auto-completes USER-TEST, which means a USER-TEST "fail" does not pause the run. Effectively Mode 3 has a different fail-soft contract: even validation checkpoints are bypassed.
- **Critical-error definition is left open** — the framework relies on the agent's judgment about when "critical" applies. This is itself a soft-power limit on the rule.

## Cross-References

### Relies On Assumptions
- **First-retry success rate is non-trivial** — i.e., a meaningful fraction of failed tests pass on a second attempt with fresh reasoning.
- **Two-retry success rate is small enough to ignore** — i.e., extending to N>1 retries would not significantly improve completion rate.
- **Skipped tasks can be recovered later** by human inspection of `progress.md` and `execution-state.json`.
- **The agent can identify "critical errors"** correctly enough to use the escalation escape sparingly.
- **Dependency-miss is detectable mid-execution** — the agent must correctly identify when a task's dependency is unmet rather than attempting to bull through.

### Protected By Interceptions
- **"Continue until USER-TEST-{N} reached"** (`SKILL.md.pre-codify:1232`) — caps the autonomous run length.
- **"Update execution state after each task"** (`SKILL.md.pre-codify:1233`) — ensures even skipped tasks are recorded.
- **Rollback escape hatch** (`SKILL.md:266`) — provides the user a fully recoverable exit when auto-fix accumulates problems.

### Composes With Patterns
- **Four-mode autonomy ladder** (`prd-taskmaster--economic--four-mode-autonomy-ladder.md`) — bounded auto-fix is the per-task discipline that makes Modes 2 and 3's parallelism economically defensible.
- **Fixed checkpoint cadence every five tasks** (`prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md`) — the every-5 USER-TEST is the human-review point where accumulated skips are surfaced.
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — Layer 3's USER-TEST is where bounded-skip outcomes get human review.

### Instances Across Frameworks
- **Claude Code's auto mode** has a similar fail-soft posture (course corrections expected, destructive-action confirmation preserved) but does not use a literal "retry once, skip" formula — it leaves more to agent judgment.
- **Get-Shit-Done's** retry-on-test-failure has comparable bounded-retry semantics; GSD documents this more explicitly in some agent prompts.
- **BMAD's** halt-as-circuit-breaker (`bmad--economic--halt-as-circuit-breaker.md`) is the more conservative version — BMAD halts on failure rather than retrying, relying on adversarial review agents to catch issues. PRD-Taskmaster's "retry once" is intermediate between BMAD's halt and an unbounded-retry posture.
- **Spec Kit / OpenSpec** do not have comparable autonomous execution loops, so no analog.

### Theory Linkage
This pattern is the framework's **error-theory** countermeasure for the failure mode it most fears at execution time: cascading auto-correction failures. By bounding retries and forcing logged skips, the framework treats failures as *isolated events* rather than *cascading conditions* — a defensive position consistent with `cascade-model: isolated failures with circuit-breaker` rather than `cascading failures with backstop`. It also serves the **autonomy-theory**: bounded auto-fix makes the autonomy ladder's higher rungs (Modes 2, 3) economically defensible, since a 5-way parallel execution with unbounded retries would be unmanageable.

## Economic Attributes
- **Cost Tier**: low — bounded by construction. Each task costs at most 2× its single-attempt token cost. Skipped tasks cost a `progress.md` entry.
- **When to Skip**: The rule does not apply in Mode 4 (Manual). Within Modes 1–3, the rule is non-negotiable.
- **Tradeoff**: Buys tail-risk control on autonomous runs (no runaway retry loops, no compounding failures) at the price of forfeiting some completion rate (tasks that would have passed on retry 3+ are skipped). The framework's choice of `1` retry rather than `0` or `≥2` reveals a calibrated belief about transient-vs-persistent failure distributions in LLM test execution. The dependency-miss zero-retry rule reveals a separate belief: structural failures are not transient and should fail fast. Sacrifices the optionality of "try harder" — autonomous mode is structurally limited in how much effort it can throw at any single task. Reveals authorial preference for *predictable cost ceilings* over *maximum completion rate*.
