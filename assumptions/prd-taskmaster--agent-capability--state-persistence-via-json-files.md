# Assumption: Cross-Session State Lives in Project-Local JSON Files

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 32-38
- **Quote**:
> SKILL_DIR = Path(__file__).parent
> TEMPLATE_DIR = SKILL_DIR / "templates"
> TASKMASTER_DIR = Path(".taskmaster")
> TASKMASTER_DOCS = TASKMASTER_DIR / "docs"
> TASKMASTER_SCRIPTS = TASKMASTER_DIR / "scripts"
> TASKMASTER_STATE = TASKMASTER_DIR / "state"
> TASKMASTER_TASKS = TASKMASTER_DIR / "tasks"

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 209-226 — `_read_execution_state` reads `.taskmaster/state/execution-state.json`.
- **File**: prd-taskmaster/script.py:_SCRIPT_TRACK_TIME, Line 717 — `STATE_FILE = Path(".taskmaster/state/time-tracking.json")`.
- **File**: prd-taskmaster/script.py:_SCRIPT_LEARN_ACCURACY, Line 800 — reads from same time-tracking.json.
- **File**: prd-taskmaster/script.py:_SCRIPT_EXECUTION_STATE, Line 919 — `STATE_FILE = Path(".taskmaster/state/execution-state.json")`.
- **File**: prd-taskmaster/script.py, Lines 633-662 — `cmd_log_progress` appends to `.taskmaster/docs/progress.md`, the human-readable progress log.

## The Assumption

PRD-Taskmaster's state-persistence model is "JSON files in `.taskmaster/state/` and markdown in `.taskmaster/docs/`". The framework provides three persistent state stores:
1. `.taskmaster/state/execution-state.json` — current task / subtask / mode for crash recovery
2. `.taskmaster/state/time-tracking.json` — start/complete timestamps and durations
3. `.taskmaster/reports/estimation-accuracy.json` (dogfood version) — calibration history

Plus the human-readable `progress.md`. These are local to the project tree, intended to persist across all sessions, and the agent reads them via `Read` or `Bash` on every preflight.

## Why This Is an Assumption

A framework with a different state model would use (a) cloud KV (for cross-machine continuity), (b) sqlite (for transactional integrity), (c) git itself (commit state files for history and rollback), (d) ephemeral state with re-derivation. PRD-Taskmaster picks plain JSON files plus appended markdown — readable by humans, readable by Python, readable by `Read`. The choice is consistent with the broader prosthetic-cognition theme: state IS the documentary artifact.

## Implications

- State is `.gitignore`-d (per the Phase 1 report: `.taskmaster/state.json` and `.taskmaster/tasks/*.json` are git-ignored), so cross-machine continuity requires a different sync mechanism (e.g., users would need to remove the gitignore line if they wanted state in git).
- Crash recovery depends on these files having been written before the crash; there's no fsync, no atomic-rename, no transaction.
- A user who switches machines mid-project (laptop → desktop) loses their crash-recovery state and time-tracking data unless they manually copy `.taskmaster/state/`.
- The progress.md log is the only state that's intended to be committed (per Phase 1 it's NOT in the gitignore list) — it serves as the durable, human-readable history.
- Two parallel agents would race on the JSON files (see also `solo-developer-collaboration-model`).
- Schema migrations across versions are not handled — a v3.0 framework reading a v2.0 state file would either work (compatible fields) or `try/except` swallow.

## Dependencies and Conflicts

### Depends On
- Local filesystem persists across sessions.
- JSON serialization is stable across framework versions.
- The `.taskmaster/` directory is never deleted by accident.
- Single-actor concurrency (no two agents writing simultaneously).

### Conflicts With
- Cloud-state frameworks that use a managed substrate.
- Multi-machine workflows requiring cross-host state.
- Strict-integrity frameworks requiring transactional state writes.

### Related Patterns
- Filesystem-as-state-machine.
- Append-only progress.md as durable forensic log.
- JSON-marshaled outputs that double as state writes.

### Related Interceptions
- `try/except (json.JSONDecodeError, KeyError): pass` swallow in state reads (script.py:225-226) — silent failure-mode countermeasure that hides corruption.

### Theory Linkage
- **externalization-theory** (prosthetic-cognition, declarative): state is documentary — the JSON files literally document where the agent is in its work.
- **error-theory** (architectural): state corruption is treated as a recoverable architectural issue (re-init, start fresh) rather than a catastrophic one.
