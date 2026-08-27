# Interception: Crash-State Resume Detection at Workflow Entry

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Loss of in-progress work when an autonomous-execution session crashes, terminates, or is interrupted — the next session would otherwise start fresh, redo completed tasks, or skip past unfinished ones without acknowledgement
- **Delivery Mechanism**: structural-constraint (`script.py preflight` reads `execution-state.json`) + prompt-text (Step 1 resume sub-flow)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 50-58
- **Quote**:
> Returns JSON: `has_taskmaster`, `prd_path`, `task_count`, `tasks_completed`, `tasks_pending`, `taskmaster_method`, `has_claude_md`, `has_crash_state`, `crash_state`.
>
> **If `has_crash_state` is true**: Present resume options to user:
> 1. Continue from last subtask
> 2. Restart current task
> 3. Resume from last checkpoint
> 4. Start fresh
>
> **Then proceed to Step 2.**

- **File**: `prd-taskmaster/script.py`
- **Lines**: 209-235 (approx — `_read_execution_state`)
- **Quote** (paraphrased — function reads `.taskmaster/state/execution-state.json`):
> def _read_execution_state() -> dict:
>     """Read crash recovery state from .taskmaster/state/execution-state.json."""
>     state_file = TASKMASTER_STATE / "execution-state.json"
>     if not state_file.is_file():
>         return {"has_incomplete": False}

- **File**: `prd-taskmaster/.taskmaster/scripts/execution-state.py`
- **Lines**: 1-88 (whole file — class-based state manager)
- **Quote** (purpose):
> Persists `current_task`, `current_subtask`, `mode`, `last_updated`, `completed_tasks`. Updated by `start|complete|checkpoint` calls during execution.

## The Interception

### Trigger
Always-on at workflow entry (Step 1). Triggered automatically by `cmd_preflight` reading `.taskmaster/state/execution-state.json`. The crash-state condition is set when `has_incomplete` is true in the state file — meaning a previous session began executing a task and did not complete or checkpoint it.

### Redirect
Instead of starting a new workflow, the agent presents a 4-option recovery menu:
1. **Continue from last subtask** — finest-granularity resume, picks up where execution literally stopped.
2. **Restart current task** — coarser, abandons subtask progress but keeps task position.
3. **Resume from last checkpoint** — coarsest, jumps to the last successful task-merge point.
4. **Start fresh** — explicit acknowledgement that the user is discarding the in-progress state.

The user choice determines which downstream state is consulted:
- (1) reads `current_subtask` field
- (2) reads `current_task` field
- (3) reads `completed_tasks` (last entry → reset to that checkpoint)
- (4) clears state file

### Mechanism
**Two-layer mechanism**:

1. **State persistence**: `execution-state.py` writes `start`, `complete`, `checkpoint` events to `.taskmaster/state/execution-state.json` during normal execution. Writes are flushed per-event, so the file reflects state up to the last successful write.

2. **Resume detection**: `_read_execution_state` checks `has_incomplete` field on every preflight. If a task was started but not completed (or checkpointed), `has_incomplete` is true.

The interception works because **state is written eagerly** (per-event) and **read at every entry point**. There is no "should we check?" — the check is structural.

The 4-option menu in the prompt is itself a UX-design choice that exposes recovery granularity to the user. Most frameworks offer only "resume" or "fresh"; this framework distinguishes finer recovery levels.

## Failure Mode Analysis

### What Goes Wrong Without This
**Without state persistence**: a crashed session loses its place. The next session has no memory of what was attempted. The user must reconstruct progress from `progress.md` (manual) or git log (manual). Worst case: completed-but-not-merged work is rediscovered as "needs to be done again", causing duplicate tasks or merge conflicts.

**Without resume detection**: even with the state file present, the agent would not consult it on entry. The state would be silent metadata.

**Without granular recovery options**: a single binary "resume / fresh" forces the user to accept all-or-nothing. If a subtask was halfway through but the agent's understanding of that subtask was wrong, "continue from last subtask" is worse than "restart current task". The 4-option granularity gives the user authority over recovery scope.

### How Common Is This Failure
Crashes/interruptions in autonomous-execution sessions are common:
- Context window exhaustion mid-task
- Network failures during MCP calls
- User-initiated interruption (Ctrl-C, tab close)
- Token-budget caps hit
- Tool failures cascading

The framework's authors evidently consider this routine — they made crash recovery a first-class concern (Step 1 of the workflow has it as the only inline conditional).

### Model Specificity
General. All LLMs lose state across session boundaries by default; the framework's prosthetic-cognition stance (state lives in files, not model memory) is the response.

## Layering

### Layer Depth
**Multi-layer**:

- **Layer 1 (this interception)**: detect crash state and offer recovery
- **Layer 2**: `execution-state.py` writes per-event (the substrate that makes detection possible)
- **Layer 3**: `track-time.py` records UTC timestamps (additional context for the user when triaging)
- **Layer 4**: `progress.md` append-only log (human-readable trail)
- **Layer 5**: git checkpoint tags (the actual revertible state)

This interception depends on **Layer 2** to have written data eagerly; if `execution-state.py` is silent or buggy, Layer 1 can detect nothing.

### Related Interceptions
- `prd-taskmaster--attention-director--preflight-environmental-routing` — the parent interception that consumes `has_crash_state`
- `prd-taskmaster--failure-mode-countermeasure--rollback-backup-branch-before-reset` — the destructive-recovery sibling for "things went so wrong we need to roll back"
- `prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker` — the upstream cascade-prevention layer; together with this interception they bracket the autonomous-execution risk

### Guards Pattern
- `recovery` behavioral pattern
- `state-persistence` agent-capability pattern — the framework treats state-persistence as a platform requirement and provides its own
- `prosthetic-cognition` externalization theory — state lives in files because the model cannot be trusted to remember
- `cascade-model` threat-model — explicit modelling of how crashes propagate (or are contained)

### Based On Assumption
- `prd-taskmaster--llm-behavior--no-cross-session-memory`
- `prd-taskmaster--threat-model--environment-adversarial-crash-likely-during-autonomous`
- `prd-taskmaster--user-interaction--user-prefers-granular-recovery-options` — the 4-option menu rather than binary
- `prd-taskmaster--agent-capability--state-persistence-via-json-files`

## Effectiveness

### Evidence of Effectiveness
- **Always-on at Step 1** — cannot be skipped, structural.
- **4-option granularity** — user has agency over recovery scope rather than being forced into framework defaults.
- **`has_crash_state` is a top-level boolean** — single check, no parsing required.
- **`crash_state` field carries the full state object** when truthy — the agent can present details (mode, task, subtask, last update) without additional file reads.
- **Self-cleaning**: option 4 ("Start fresh") gives the user an escape hatch from stale state, preventing the recovery affordance from becoming a trap.
- **Eager per-event writes**: `execution-state.py`'s `start|complete|checkpoint` interface flushes per call, minimising the window between state and reality.

### Potential Weaknesses
- **No staleness check**: if the state file is months old and from a different project iteration, the agent would still treat it as crash state. There is no `last_updated` freshness threshold (the field is recorded but not consulted).
- **Two implementations diverge**: the framework's embedded `_SCRIPT_EXECUTION_STATE` (in `script.py`) and the dogfooded `.taskmaster/scripts/execution-state.py` have different schemas (`last_updated` vs `last_update`, etc. — see Phase 1 framework report). A project that mixes versions could read state with the wrong key.
- **`has_incomplete` field semantics are loose**: anything start-without-complete counts. A long-running task interrupted at second 1 looks the same as one interrupted at minute 30 of work — recovery cost differs but the menu does not.
- **Option 1 ("continue from last subtask") may be unsafe** if the subtask had partial side effects (file writes, git commits, network calls) that won't be cleanly resumed. There is no "side-effect inventory" surfaced.
- **Option 4 ("Start fresh") clears state but does not clean up**: leftover branches, uncommitted files, partial commits remain. The interception offers fresh-state but not fresh-environment.
- **State file must be writable on every event** — performance cost is non-zero, especially for `track-time.py` + `execution-state.py` together hitting disk per task/subtask.

### Comparable Approaches
- BMAD's sprint-status file serves a similar role but is checked at session start, not crash detection — different failure mode emphasis.
- OpenSpec's CLI-JSON contract surfaces incomplete proposals but does not have a per-task granular crash-state.
- Claude Code's session-management does not require frameworks to provide their own crash recovery; this framework opts for explicit handling because autonomous execution can run for many sessions.
- Get-Shit-Done has similar state-persistence patterns.
- The 4-option recovery granularity is more sophisticated than most peer frameworks' resume affordances.

## Layering with Persistence Substrate

This interception is unusual in that **it cannot exist without its substrate** (`execution-state.py` writing per-event). The framework's choice to provision state-persistence as a runtime utility (materialised at Step 10 via `gen-scripts`) rather than relying on host platform state-persistence is itself a *platform-capability assumption*: the framework cannot trust Claude Code to provide cross-session state, so it builds its own. This is a signature of the framework's prosthetic-cognition externalisation-theory stance.
