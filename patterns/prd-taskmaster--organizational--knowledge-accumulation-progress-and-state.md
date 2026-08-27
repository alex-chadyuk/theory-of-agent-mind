# Pattern: Knowledge Accumulation via Progress Log and State Files

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 633–662
- **Quote**:
> def cmd_log_progress(args: argparse.Namespace) -> None:
>     """Append progress entry to .taskmaster/docs/progress.md."""
>     progress_file = TASKMASTER_DOCS / "progress.md"
>     progress_file.parent.mkdir(parents=True, exist_ok=True)
>
>     timestamp = now_iso()
>     entry = f"""
> ## Task {args.task_id}: {args.title} - COMPLETED
> **Completed**: {timestamp}
> **Duration**: {args.duration or 'N/A'}
> **Subtasks**: {args.subtasks or 'N/A'}
> **Tests**: {args.tests or 'N/A'}
> **Issues**: {args.issues or 'None'}
> **Git**: Merged to main, tagged as checkpoint-task-{args.task_id}
> """

### Additional Occurrences
- `prd-taskmaster/.taskmaster/scripts/track-time.py` — accumulates per-task / per-subtask UTC timestamps in `.taskmaster/state/task-{id}.json` files; one file per task or subtask.
- `prd-taskmaster/.taskmaster/scripts/execution-state.py` — accumulates `current_task`, `current_subtask`, `tasks_completed` list, `mode`, `last_update` in `.taskmaster/state/execution-state.json`.
- `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py` — accumulates `(task_id, estimated, actual, accuracy_pct, variance_pct)` history in `.taskmaster/reports/estimation-accuracy.json`.
- `prd-taskmaster/SKILL.md.pre-codify:1217–1227` — full progress.md entry format, identical to the codified version.
- `prd-taskmaster/SKILL.md:264` — log-progress is part of every execution mode's "All Modes Include" section.

## Pattern Description

The framework accumulates persistent project knowledge across **three coordinated artifact streams**:

1. **`.taskmaster/docs/progress.md`** — human-readable narrative log. Each task completion appends a structured entry with timestamp, duration, subtasks, tests, issues, and git checkpoint reference. The file grows monotonically; it is never rewritten.

2. **`.taskmaster/state/`** — machine-readable state files. `execution-state.json` tracks the current execution cursor (mode, current_task, current_subtask, tasks_completed list); `task-{id}.json` and `task-{id}-subtask-{n}.json` track per-task and per-subtask timing.

3. **`.taskmaster/reports/estimation-accuracy.json`** — accumulated estimate-vs-actual history. Each entry has `(task_id, estimated_minutes, actual_minutes, accuracy_percent, variance_percent)`. Aggregate statistics (`average_accuracy`, `adjustment_factor`) are recomputed on each update.

The streams differ in audience and granularity:
- **progress.md** is the human-narrative form: the user reviews it, future humans audit it, rollback notes are appended to it.
- **state files** are the machine-cursor form: the agent reads them at session start (preflight), the resume menu reads them on crash.
- **accuracy reports** are the analytical form: feed back into estimation refinement at USER-TEST checkpoints.

All three are append-mostly: progress.md is append-only; state files mutate but preserve `tasks_completed` history; accuracy reports append per task to `history` array. The pattern's signature is *no state ever lives only in the agent's context* — every observation reaches a persistent artifact.

The framework's `.gitignore` (per Phase 1 report) excludes `state.json` and `tasks/*.json` files, treating them as runtime state rather than versioned artifacts. progress.md, by contrast, is presumed to be committed (it's narrative, not state).

## Underlying Theory

The framework's belief is that LLM agents have no reliable cross-session memory, and that even within a session, accumulated project knowledge in working context degrades quickly. The structural defense is to push every observation to disk in a structured form that future sessions can read.

Three sub-beliefs:

1. **Narrative accumulation enables auditability**: progress.md as a chronological prose log lets humans (and future agents) reconstruct what happened. The structured fields (Duration, Subtasks, Tests, Issues, Git) make entries grep-able.

2. **State files enable crash recovery**: without `execution-state.json`, a process death loses the cursor; with it, the agent on restart resumes precisely. The state file is the difference between resumable and unrecoverable autonomy.

3. **Accumulated history enables learning**: the accuracy report is structurally similar to a logbook, but with numeric semantics that allow aggregate computation. The framework treats accumulated history as *the* substrate for the iterative-refinement loop.

The choice to write three artifact streams rather than one unified one reflects a separation-of-concerns belief: human-readable narrative, machine-readable state, and analytical history have different consumption patterns and shouldn't be merged. The framework pays the redundancy cost (some information appears in all three) for the consumption-side simplicity.

The append-mostly discipline reflects another belief: history should be additive. Mutating prior entries would lose information; appending preserves it. The only sanctioned mutation is the running-summary fields in `execution-state.json` (current_task, current_subtask) — and even there, `tasks_completed` is append-only.

## Mechanism

### Structure

**Per-task accumulation**:
1. Pre-task: `track-time.py start <task_id>` → writes `.taskmaster/state/task-{id}.json` with start_time.
2. Pre-task: `execution-state.py start_task <task_id>` → updates `current_task`, `last_update` in `execution-state.json`.
3. Post-task: `track-time.py complete <task_id>` → updates task state file with end_time, durations.
4. Post-task: `execution-state.py complete_task <task_id>` → appends to `tasks_completed`, clears `current_task`.
5. Post-task: `script.py log-progress --task-id ... --title ... --duration ... --subtasks ... --tests ... --issues ...` → appends entry to `progress.md`.
6. (At checkpoint) `learn-accuracy.py analyze_task` → appends to `history` in `estimation-accuracy.json`.

**Per-session reading**:
- `script.py preflight` reads `execution-state.json`, surfaces `has_crash_state`.
- `learn-accuracy.py` reads `estimation-accuracy.json` at checkpoint surfacing.
- Humans read `progress.md` for review.

**Rollback integration**:
- `rollback.sh` appends a rollback note to `progress.md` — even destructive operations leave a trail.

### Enforcement
- **Mandatory infrastructure**: every execution mode's "All Modes Include" section lists progress logging, state tracking, and time tracking.
- **Script-mediated writes**: all three streams are written by scripts; the agent does not write narrative directly.
- **Preflight integration**: state files are read at session start, making their absence visible.

### Variations
- **Handoff-only flows**: if user picks "Show TaskMaster Commands" at Step 11, no execution occurs and the accumulation streams remain empty.
- **Manual mode**: user-driven cadence may delay log-progress calls, but the discipline is preserved when invoked.
- **Rollback notes**: distinct entry type in progress.md, marking destructive events.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--state-persistence-across-sessions` (expected): JSON files survive process death.
- `prd-taskmaster--development-workflow--filesystem-as-memory` (expected): the project filesystem is the canonical accumulator.
- `prd-taskmaster--llm-behavior--no-cross-session-memory` (expected): the agent cannot rely on its own state recall.
- `prd-taskmaster--user-interaction--reviews-progress-md` (expected): humans read the narrative log for audit.

### Protected By Interceptions
- Append-only discipline — implicit `behavioral-guardrail` against history rewrites.
- Preflight reading state files — `attention-director` toward checking accumulated state at session start.
- `.gitignore` excludes ephemeral state — prevents pollution of the versioned history with transient state.

### Composes With Patterns
- `prd-taskmaster--organizational--iterative-refinement-estimate-feedback` — accumulated accuracy history feeds the loop.
- `prd-taskmaster--behavioral--recovery-via-rollback-tags` — accumulated state files enable crash resume; tag history enables rollback.
- `prd-taskmaster--organizational--context-injection-preflight-and-claude-md` — preflight reads accumulated state.
- `prd-taskmaster--behavioral--commit-discipline-atomic-task-commits` — progress.md mirrors commit metadata.

### Instances Across Frameworks
- **OpenSpec**: artifact graph + tasks.md is the analog; structurally simpler (one file per change).
- **BMAD**: step-file frontmatter + sprint logs.
- **Spec Kit**: tasks.md + state in `.specify/`.
- **Claude Code**: CLAUDE.md + harness-managed conversation state.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: project memory lives in three coordinated file streams, not in the agent's context window. The framework's stance is that the agent should be a transient processor of persistent state, not a stateful entity itself.

Also serves **error-theory** with `architectural` orientation: failures (crashes, drift, miscalibration) are recovered or detected via accumulated artifacts.

## Economic Attributes
- **Cost Tier**: low — append-only writes are cheap; aggregate recomputation is bounded by history length (clamped by [10, 40] task ceiling).
- **When to Skip**: never within execution flows. Handoff-only flows naturally don't accumulate.
- **Tradeoff**: small per-task write overhead and modest disk footprint in exchange for crash recovery, audit trail, and learning substrate. The three-stream redundancy costs duplication for consumption-side simplicity.
