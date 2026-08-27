# Pattern: Incremental Delivery via Branch-per-Task

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 263–267
- **Quote**:
> ### All Modes Include
>
> - **DateTime tracking**: `python3 .taskmaster/scripts/track-time.py start|complete <task_id> [subtask_id]`
> - **Progress logging**: `python3 ~/.claude/skills/prd-taskmaster/script.py log-progress --task-id <id> --title "..." --duration "..." --subtasks "..." --tests "..." --issues "..."`
> - **Git policy**: Branch per task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with checkpoint tag
> - **Rollback**: If user says "rollback to task X", run `bash .taskmaster/scripts/rollback.sh X`
> - **State tracking**: `python3 .taskmaster/scripts/execution-state.py start|complete|checkpoint <task_id>`

### Additional Occurrences
- `prd-taskmaster/SKILL.md:269–278` — "Sequential to Checkpoint" mode walks the per-task increment cycle: start time → create branch → for each subtask {sub-branch, implement, test, commit, merge} → complete time → log → merge to main with checkpoint tag.
- `prd-taskmaster/SKILL.md.pre-codify:1195–1216` — full git policy detail: feature branch per task, sub-branch per subtask, checkpoint tag per task completion.
- `prd-taskmaster/script.py:cmd_log_progress` (lines 633–662) — "Merged to main, tagged as checkpoint-task-{args.task_id}" — every task completion is canonicalized as a tag.
- `prd-taskmaster/SKILL.md:191–202` — Step 9 (gen-test-tasks) inserts USER-TEST tasks every 5 implementation tasks, bounding each delivery increment.
- `prd-taskmaster/.taskmaster/scripts/execution-state.py` — `complete_task` appends to `tasks_completed` list, building an explicit increment history.

## Pattern Description

Work is delivered in **task-sized increments**, each isolated as a git feature branch with subtask-level sub-branches, validated independently, and merged back to main with a `checkpoint-task-{id}` annotated tag. The increments compose into USER-TEST groups of 5: every 5 tasks, the framework forces a manual validation checkpoint before allowing further increments.

The granularity is multi-level:

1. **Subtask increment**: implement, test, commit on sub-branch, merge to task branch, delete sub-branch.
2. **Task increment**: complete all subtasks, verify tests pass, merge task branch to main, create `checkpoint-task-{id}` tag, delete task branch, log to `progress.md`.
3. **Checkpoint increment** (every 5 tasks): USER-TEST task pauses execution for manual validation before next group of 5.

Each level produces a *recoverable artifact*: subtask commits are bisectable, task tags are rollback targets, USER-TEST passes mark validated milestones. The scheme makes "incremental delivery" structurally true — at any moment the project is at a known recoverable state.

The pattern is enforced uniformly across all four execution modes (Sequential / Parallel / Full / Manual). Even Full Autonomous mode preserves branch-per-task, checkpoint tags, and progress logging.

## Underlying Theory

The framework's belief is that long-running autonomous work degrades exponentially when failures cannot be locally isolated. Without per-task isolation:

- A bad implementation in task 7 contaminates tasks 8–12 if they all share a branch.
- Rollback becomes impossible at any granularity finer than "the whole project".
- The agent cannot re-attempt a failed task without redoing the work that came after.

Branch-per-task makes failures *contained* — task 7's failure does not block task 8 if task 8 is independent (parallel mode), and rolling back task 7 does not affect tasks 1–6.

Checkpoint tags make rollback *parameterized*: `rollback.sh 3` resets to `checkpoint-task-003` precisely. Without tags, the agent would have to remember commit SHAs.

USER-TEST every 5 tasks reflects a separate belief: humans can effectively review groups of 5 task-sized increments. Larger groups overflow human attention; smaller groups create unnecessary friction. The cadence is hard-coded in `cmd_gen_test_tasks` (line 520: `for i in range(5, total + 1, 5)`).

The pattern is also the precondition for the rollback affordance — the framework's "rollback to task X" feature is meaningless without the per-task tag structure.

## Mechanism

### Structure
For each task:
1. `track-time.py start <task_id>`
2. `git checkout -b task-{id}-{slug}` (feature branch)
3. For each subtask:
   - `track-time.py start <task_id> <subtask_id>`
   - `git checkout -b task-{id}-subtask-{n}` (sub-branch)
   - Implement (TDD: RED → GREEN → REFACTOR)
   - Run tests
   - Commit with descriptive message
   - `git checkout task-{id}-{slug}` and merge sub-branch
   - Delete sub-branch
   - `track-time.py complete <task_id> <subtask_id>`
4. Verify all subtasks merged.
5. Run full test suite and blind-validator.
6. `git checkout main` and merge task branch.
7. `git tag -a checkpoint-task-{id} -m "Completed task {id}"` (annotated tag).
8. `git branch -d task-{id}-{slug}`.
9. `script.py log-progress --task-id ...` (append to `progress.md`).
10. `track-time.py complete <task_id>` and `execution-state.py complete <task_id>`.
11. If next task is USER-TEST, halt for manual validation.

### Enforcement
- **Prompt-level**: every execution mode lists branch-per-task in its "All Modes Include" or per-mode subsection.
- **Structural**: rollback.sh requires checkpoint tags to function; the rollback affordance presumes tags exist.
- **Logging**: `log-progress` records "Merged to main, tagged as checkpoint-task-{id}" — every entry references the tag, making missing tags visible.
- **State machine**: `execution-state.py` records `tasks_completed` as a list; resuming reads this list.

### Variations
- **Parallel mode**: up to 3 concurrent task branches; merge conflicts handled automatically. The branch-per-task discipline is the precondition that makes parallelism safe.
- **Full Autonomous**: up to 5 concurrent branches; auto-completes USER-TEST tasks. Branch discipline preserved.
- **Manual mode**: user-driven, but the same git policy applies.
- **Subtask vs task granularity**: subtask sub-branches are deleted on merge to task branch; task branches are deleted on merge to main. Tags are kept for both.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--git-available` (expected): the host project uses git.
- `prd-taskmaster--agent-capability--shell-bash-available` (expected): the agent can run git commands directly.
- `prd-taskmaster--development-workflow--main-branch-merge-target` (expected): "main" is the integration branch (the framework hardcodes "main" in the policy).
- `prd-taskmaster--llm-behavior--maintains-branch-discipline` (expected): the agent will not skip branch creation under autonomous mode.

### Protected By Interceptions
- "Force push to main/master" — Never-Do list (`CLAUDE.md.template:600`) — `behavioral-guardrail` against destroying tag history.
- Rollback safety confirmation (`SKILL.md.pre-codify:1019–1023`): `yes/no` gate before destructive `git reset --hard`.
- Backup branch creation in `rollback.sh` — pre-rollback safety net.

### Composes With Patterns
- `prd-taskmaster--organizational--user-test-checkpoint-cadence` — bounds the increment-grouping cadence.
- `prd-taskmaster--behavioral--recovery-via-rollback-tags` — rollback is the inverse of incremental delivery.
- `prd-taskmaster--behavioral--commit-discipline-atomic-task-commits` — the per-commit structure inside the branch policy.
- `prd-taskmaster--organizational--parallel-safety-via-branch-isolation` — branch-per-task is what makes parallelism safe.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — increments accumulate as progress.md entries.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--append-only-incremental-building` — append-only, but artifact-based rather than branch-based.
- **OpenSpec**: tasks have checkboxes but no enforced git discipline.
- **Spec Kit**: per-task implementation but no enforced branching policy.
- **Claude Code**: no built-in branch-per-task pattern.

### Theory Linkage
Implements an **autonomy-theory** position toward `graduated-autonomy`: incremental delivery with checkpointing is what makes higher autonomy modes (Parallel, Full Autonomous) safe. Without branch-per-task, Full Autonomous would be reckless; with it, individual task failures are containable.

Also implements **error-theory** with an `architectural` orientation: failures are isolated by structure (branches, tags) rather than by careful agent reasoning.

## Economic Attributes
- **Cost Tier**: medium — git branching/merging overhead per task is non-trivial but bounded.
- **When to Skip**: never per the prompt. All four execution modes preserve the policy.
- **Tradeoff**: branch/tag overhead in exchange for granular rollback, parallel safety, and bisectable history. The cost rises with task count but is bounded by the [10, 40] task-count clamp.
