# Assumption: Filesystem-Backed State Persists Across Sessions and Crashes

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 209-226
- **Quote**:
> def _read_execution_state() -> dict:
>     """Read crash recovery state from .taskmaster/state/execution-state.json."""
>     state_file = TASKMASTER_STATE / "execution-state.json"
>     ...
>         return {
>             "has_incomplete": state.get("status") == "in_progress",
>             "last_task": state.get("current_task"),
>             ...
>         }

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 913-991 (embedded `_SCRIPT_EXECUTION_STATE`) — `STATE_FILE = Path(".taskmaster/state/execution-state.json")` and `STATE_FILE.parent.mkdir(parents=True, exist_ok=True)`. State writes are atomic-naive (no temp + rename).
- **File**: prd-taskmaster/script.py, Lines 717, 800 — `track-time.py` and `learn-accuracy.py` both write to `.taskmaster/state/time-tracking.json` and `.taskmaster/reports/estimation-accuracy.json`.
- **File**: prd-taskmaster/script.py, Lines 633-662 — `cmd_log_progress` appends to `.taskmaster/docs/progress.md`, expecting that file to persist.
- **File**: prd-taskmaster/SKILL.md, Lines 52-57 — "**If `has_crash_state` is true**: Present resume options" — the framework's crash-recovery flow assumes the JSON state file actually survives a crash.
- **File**: prd-taskmaster/.taskmaster/scripts/execution-state.py, Lines 30-34 — `with open(self.state_file, 'w') as f: json.dump(self.state, f)` — direct overwrite, no fsync.

## The Assumption

PRD-Taskmaster assumes the project working directory is durable across sessions, across machine reboots, across agent crashes, and across Claude Code restarts. Specifically: `.taskmaster/state/execution-state.json` must be readable on session N+1 with the contents written on session N; `.taskmaster/state/time-tracking.json` must accumulate across multiple agent invocations; `progress.md` must be append-friendly. The framework treats the host filesystem as both write-through and crash-consistent without using any of the standard durability primitives (atomic rename, fsync, file locks).

## Why This Is an Assumption

This presumes (a) the agent runs on the user's local filesystem (not a per-call ephemeral container), (b) the user does not regularly clear the project workspace, and (c) concurrent writes are impossible because only one agent operates at a time. A framework that did not make this assumption would either use a managed-state primitive (cloud KV store, append-only log with atomic semantics) or accept that state is best-effort and re-derive on every session. PRD-Taskmaster goes the durability-by-default route despite providing no atomicity guards.

## Implications

- Sessions that get reset to a clean container (some platform agent runtimes) lose the state file and silently lose crash-recovery capability.
- A power loss mid-write to `execution-state.json` can corrupt the JSON (no temp + rename) — the next preflight will fail to parse and silently treat it as "no incomplete work" (script.py:225-226 swallows JSONDecodeError).
- Two parallel agents (e.g., a user running the skill twice) will race on the same file with no locking — last-writer wins.
- The "every-5-tasks USER-TEST" checkpoint cadence assumes the state advances forward only — there is no compensation if state goes backward (e.g., user manually edits the JSON).
- Progress logs grow forever — no rotation, no truncation.

## Dependencies and Conflicts

### Depends On
- Local-FS-style durability semantics.
- Single-agent-at-a-time concurrency model.
- User does not delete `.taskmaster/state/`.
- JSON deserialization succeeds on every read (no schema migrations).

### Conflicts With
- Cloud agent platforms with ephemeral working directories.
- Multi-agent / multi-tenant deployments writing to the same project.
- Frameworks that mistrust local FS and use a managed state layer.

### Related Patterns
- Crash-recovery preflight read (`cmd_preflight` reads state at every invocation).
- Append-only progress.md as durable-log artifact.
- Iterative-refinement loop where `learn-accuracy.py` reads its own prior writes.

### Related Interceptions
- `try/except JSONDecodeError` swallow in `_read_execution_state` is a quiet failure-mode countermeasure that hides corruption.

### Theory Linkage
- **externalization-theory** (prosthetic-cognition): the framework's "memory" is documentary — JSON files in `.taskmaster/state/` ARE the framework's session-spanning brain.
- **error-theory** (architectural): crashes are treated as a recoverable architectural failure (state survives, resume from state) rather than a psychological one.
