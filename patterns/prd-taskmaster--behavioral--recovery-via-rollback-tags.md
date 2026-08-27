# Pattern: Recovery via Rollback Tags and Crash Resume

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: recovery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 266
- **Quote**:
> - **Rollback**: If user says "rollback to task X", run `bash .taskmaster/scripts/rollback.sh X`

### Additional Occurrences
- `prd-taskmaster/SKILL.md.pre-codify:1235–1240` — pre-codify rollback procedure: "If user types 'rollback to task X' at ANY TIME: 1. STOP current work immediately, 2. Run: bash .taskmaster/scripts/rollback.sh X, 3. Wait for user confirmation, 4. Resume as user directs".
- `prd-taskmaster/SKILL.md.pre-codify:1010–1037` — full rollback dialog with safety confirmation, backup branch, progress.md note.
- `prd-taskmaster/.taskmaster/scripts/execution-state.py` — provides crash-resume: persists `current_task`, `current_subtask`, `tasks_completed`; `has_incomplete_work()` and `get_resume_point()` enable detection.
- `prd-taskmaster/SKILL.md:50–57` — Step 1: "If `has_crash_state` is true: Present resume options to user: 1. Continue from last subtask; 2. Restart current task; 3. Resume from last checkpoint; 4. Start fresh".
- `prd-taskmaster/SKILL.md.pre-codify:1228–1233` — autonomous-execution failure rules: "If task fails tests: retry once, then log and skip / If dependency missing: log and skip" — local recovery without escalation.

## Pattern Description

The framework provides **three layered recovery mechanisms** for distinct failure classes:

1. **Rollback tags**: when the user invokes "rollback to task X", `rollback.sh X` (a) creates a backup branch (`rollback-backup-{timestamp}`), (b) `git reset --hard checkpoint-task-{X}` to the per-task tag, (c) appends a rollback note to `progress.md`. The pattern is parameterized on the `checkpoint-task-NNN` tags created at every task completion.

2. **Crash resume**: at session start, `script.py preflight` reads `.taskmaster/state/execution-state.json` and surfaces `has_crash_state`. If true, the agent presents 4 resume options: continue subtask / restart task / resume from checkpoint / start fresh. The state file is written by `execution-state.py start|complete|checkpoint` so it tracks the current execution cursor.

3. **Local retry-then-skip**: in autonomous modes, "If task fails tests: retry once, then log and skip" and "If dependency missing: log and skip" are bounded local recoveries that do not escalate to the user.

The three layers cover different failure classes:
- **User-initiated regret**: rollback tags.
- **Process death / crash**: crash resume.
- **Per-task transient failure**: retry-once-then-skip.

The pattern's signature property is that *every recoverable state is reified as a persistent artifact* — git tags for rollback, JSON state files for crash resume, progress.md entries for skip logging. Recovery is therefore parameterizable, not "trust the agent to remember."

The framework deliberately *does not* implement: multi-attempt retry, exponential backoff, or automatic rollback on test failure. Failures retry once and then become user-surfaced. The simplicity is intentional.

## Underlying Theory

The framework's belief is that the most dangerous recovery patterns are unbounded ones — agents that retry forever, that backtrack speculatively, or that re-attempt tasks without limit. Each of these consumes resources without converging. Bounded recovery (retry once, then skip) is preferred because failures become observable rather than absorbed.

The asymmetry between *user-initiated* and *agent-initiated* rollback is also load-bearing:
- Rollback is **user-initiated** — the agent never decides to roll back on its own. Even on test failure, the agent skips forward; only the user can request rollback.
- Crash resume is **agent-initiated** but **user-confirmed** — the 4-option menu requires user choice, not agent autonomy.

This reflects the framework's belief that destructive operations (`git reset --hard`) cannot safely be agent-driven. The rollback script even includes a `yes/no` confirmation gate before resetting (`SKILL.md.pre-codify:1019–1023`).

The crash-resume mechanism is calibrated to the framework's main failure class: long-running autonomous execution sessions die mid-task (network, timeout, tool error). Without the state file, the agent on restart has no idea what completed. With it, the agent resumes precisely.

The retry-once-then-skip rule reflects a deeper stance: the framework treats failures as *information to surface* rather than *problems to silently overcome*. A task that fails twice in a row indicates a deeper issue worth USER-TEST attention, not more retries.

## Mechanism

### Structure

**Rollback flow** (user-initiated):
1. User types "rollback to task X" at any time.
2. Agent STOPs current work immediately.
3. Agent invokes `bash .taskmaster/scripts/rollback.sh X`.
4. Script creates `rollback-backup-{timestamp}` branch from current HEAD.
5. Script `git reset --hard checkpoint-task-{X:03d}` to the tag.
6. Script appends rollback note to `progress.md`.
7. Script asks for user confirmation before proceeding.
8. Agent resumes per user direction (resume from here / redo task X / skip / manual).

**Crash resume flow** (agent-initiated):
1. Session starts.
2. Step 1 preflight reads `.taskmaster/state/execution-state.json`.
3. If `current_task` is non-null and not in `tasks_completed`, `has_crash_state = true`.
4. Agent surfaces 4-option resume menu to user.
5. User picks; agent resumes accordingly.

**Local retry-then-skip flow**:
1. Task fails tests.
2. Agent retries once.
3. If still fails: log issue to `progress.md`, mark task as skipped, continue to next task.
4. (Skipped tasks accumulate; presumably surface at the next USER-TEST checkpoint.)

### Enforcement
- **Rollback**: prompt-level instruction ("If user says 'rollback to task X'...") plus structural — `rollback.sh` is the only sanctioned reset path.
- **Crash resume**: structural — Step 1 mandates preflight, preflight reads state, `has_crash_state=true` is a typed branch in the workflow.
- **Retry-once**: prompt-level only, in the autonomous-execution rules. No structural enforcement; relies on agent compliance.
- **Safety**: rollback script's `yes/no` gate is the structural defense against unintended resets.

### Variations
- **Manual mode rollback**: user can type "rollback to task X" or use Manual mode to step through any task again.
- **Skip vs. fail-stop**: the framework chooses skip-and-continue rather than halt-on-error in autonomous modes — failures don't block progression, they accumulate.
- **Dependency missing**: same skip behavior as test failure; no distinction is made between "code is wrong" and "prerequisite is missing".

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--git-tags-survive` (expected): `checkpoint-task-NNN` tags persist; not deleted by collaborators.
- `prd-taskmaster--agent-capability--state-persistence-across-sessions` (expected): `.taskmaster/state/execution-state.json` survives process death.
- `prd-taskmaster--user-interaction--user-issues-rollback-command` (expected): the rollback affordance assumes the user knows the command and uses it on regret.
- `prd-taskmaster--llm-behavior--bounded-retry-prevents-cascade` (expected): one retry is enough to absorb transient errors without compounding.

### Protected By Interceptions
- Rollback `yes/no` confirmation — `behavioral-guardrail` against unintended `git reset --hard`.
- Backup branch creation in `rollback.sh` — `failure-mode-countermeasure` against rollback-of-rollback.
- "Force push to main/master" in Never-Do list — protects rollback target.
- "If task fails tests: retry once, then log and skip" — `behavioral-guardrail` against unbounded retry.

### Composes With Patterns
- `prd-taskmaster--behavioral--incremental-delivery-branch-per-task` — checkpoint tags created by incremental delivery are the rollback parameters.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — both rollback notes and state files accumulate in the project state directory.
- `prd-taskmaster--organizational--context-injection-preflight-and-claude-md` — crash state is part of the preflight envelope.
- `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints` — skipped tasks should surface at USER-TEST.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--spec-revision-loop-with-revert` — has spec-level revert; PRD-Taskmaster is implementation-level.
- **OpenSpec**: parallel-archive cascade has known crash-recovery gaps (per OpenSpec Phase 1 report); PRD-Taskmaster's per-task tags are stronger.
- **Spec Kit**: no equivalent; relies on git's general recovery.
- **Claude Code**: harness-level checkpointing; no per-task tag scheme.

### Theory Linkage
Implements an **error-theory** position with `architectural` orientation: failures are recovered via persistent artifacts (tags, state files), not via agent self-correction. The retry-once-then-skip rule demonstrates a *bounded-failure* model: the framework cares more about surface-ability of failures than about absorbing them.

## Economic Attributes
- **Cost Tier**: low — recovery infrastructure is mostly free at runtime; cost is paid only when invoked.
- **When to Skip**: rollback and crash resume can never be skipped (they are user-driven or detection-driven). Local retry-once is the only adjustable knob.
- **Tradeoff**: per-task git tag overhead and state-file writes at runtime, in exchange for parameterized recovery and crash resilience. The cost is paid uniformly across all tasks; the value is paid only on failures.
