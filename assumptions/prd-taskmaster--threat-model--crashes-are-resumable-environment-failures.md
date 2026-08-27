# Assumption: Crashes Are Resumable Environmental Failures, Not Catastrophes

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 50-57
- **Quote**:
> Returns JSON: `has_taskmaster`, `prd_path`, `task_count`, `tasks_completed`, `tasks_pending`, `taskmaster_method`, `has_claude_md`, `has_crash_state`, `crash_state`.
>
> **If `has_crash_state` is true**: Present resume options to user:
> 1. Continue from last subtask
> 2. Restart current task
> 3. Resume from last checkpoint
> 4. Start fresh

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 209-226 — `_read_execution_state()` checks for `status == "in_progress"` in `.taskmaster/state/execution-state.json`. Crash detection is filesystem-state-based.
- **File**: prd-taskmaster/script.py:_SCRIPT_EXECUTION_STATE, Lines 949-991 — execution-state.py persists `current_task`, `current_subtask`, `mode`, `last_updated` after every task action.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1147-1175 — full UX walkthrough: "[Claude crashes mid-task] [User restarts 10 minutes later] / USER: continue / CLAUDE: 🔍 Checking for incomplete work... Found it!"
- **File**: prd-taskmaster/.taskmaster/scripts/execution-state.py, Lines 41-59 — `start_task` / `start_subtask` / `complete_task` save state immediately on every transition.

## The Assumption

PRD-Taskmaster treats agent crashes / session terminations as a routine, recoverable, environmental failure mode. The framework persists execution state to JSON after every task transition, scans for it on every preflight, and provides a 4-option resume menu the moment a crashed state is detected. The framework treats "the agent went away mid-task" as a normal-path event — not a catastrophe, not a security concern, not a data-loss scenario.

## Why This Is an Assumption

A framework with a more catastrophic threat model would treat mid-task crashes as data-integrity events: refuse to resume without re-validation, force a clean rebuild, or roll back to the last fully-merged commit. PRD-Taskmaster instead trusts the JSON state file to be authoritative and offers "Continue from last subtask" as the FIRST option. This is a strong claim: that the crash didn't corrupt the working tree, that the state JSON is consistent, and that resuming where the agent stopped is safe. A more defensive framework would default to "Restart current task" or "Last checkpoint" rather than mid-subtask resume.

## Implications

- The framework's recovery story is stateful (resume from last position) rather than stateless (re-derive from completed-tasks list).
- If the crash happened during a `git merge` or mid-write to `prd.md`, the resume could re-execute on inconsistent state. There is no integrity check before resuming.
- The 4 options are presented in increasing-restart order (subtask → task → checkpoint → fresh) — implicitly recommending the most-aggressive resume.
- Combined with the 5-task USER-TEST cadence, the worst-case lost-work window from a crash is 4 tasks of in-progress autonomous work that the user might not notice.
- The framework does NOT assume crashes are adversarial (no checks for `state.json` having been tampered with externally) — it trusts whatever is in the file.

## Dependencies and Conflicts

### Depends On
- Crashes are environmental (out of memory, network blip, user-cancelled session) rather than malicious.
- The state JSON is internally consistent at the moment of the crash.
- The working tree is in a recoverable state (e.g., a partial git merge is the user's problem, not the framework's).
- The user can correctly choose between the 4 resume options.

### Conflicts With
- Frameworks that require manual reverification after crashes.
- Strict-integrity frameworks where post-crash always means rebuild.
- Threat models where crash state could be adversary-controlled.

### Related Patterns
- Stateful-resume as `behavioral/recovery`.
- Filesystem-as-state-machine for session continuity.
- 4-option ladder (resume granularity) as user-facing escalation.

### Related Interceptions
- "If `has_crash_state` is true: Present resume options" — attention-director against silent resume.
- 4-option choice forces the user to acknowledge there WAS a crash before continuing.

### Theory Linkage
- **threat-model / environment-adversarial**: crashes are explicitly modeled as environmental failures, with structural recovery.
- **threat-model / cascade-model**: the cascade window is bounded by the per-task state granularity — at most one task's worth of work is in flight when a crash hits.
- **error-theory** (architectural): crash recovery is a recoverable architectural primitive, not a moral / motivational failure.
