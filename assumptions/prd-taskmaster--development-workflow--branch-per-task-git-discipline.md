# Assumption: One Git Branch Per Task, One Tag Per Completion

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 263-265, 269-279
- **Quote**:
> - **Git policy**: Branch per task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with checkpoint tag
> ...
> ### Sequential to Checkpoint
> Execute tasks one-by-one. For each task:
> 1. Start time tracking
> 2. Create feature branch
> 3. For each subtask: create sub-branch, implement, test, commit, merge to task branch
> 4. Complete time tracking
> 5. Log progress
> 6. Merge to main, create checkpoint tag

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1195-1216 — full git policy: `git checkout -b task-{id}-{slug}` / `git checkout -b task-{id}-subtask-{n}` / `git tag -a checkpoint-task-{id}` / `git branch -d task-{id}-{slug}`.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 467-484 — feature-branch workflow described as "for each major task/feature": `git checkout -b feature/user-authentication` ... merge to main when "All tests pass / Blind-validator passes / Task marked complete".
- **File**: prd-taskmaster/.taskmaster/scripts/rollback.sh, Lines 13, 42, 47 — the rollback target is `checkpoint-task-${TASK_NUM}` and the destination is hardcoded `main`.
- **File**: prd-taskmaster/script.py, Line 646 — `cmd_log_progress` writes "**Git**: Merged to main, tagged as checkpoint-task-{args.task_id}".

## The Assumption

PRD-Taskmaster prescribes a specific git topology: one feature branch per task (`task-{id}-{slug}`), one sub-branch per subtask (`task-{id}-subtask-{n}`), merge sub-branch up to task branch on subtask completion, merge task branch to `main` on task completion, tag the merge commit `checkpoint-task-NNN`. Rollback is parameterized on these tags. The framework treats this as the universal git discipline; there is no support for trunk-based development, no support for stacked PRs, no merge-queue integration, no support for non-`main` branches.

## Why This Is an Assumption

This is opinionated. Many engineering organizations practice trunk-based development with feature flags and oppose long-lived branches. Others use a stacked-PR model (Phabricator, Sapling, Graphite) that doesn't fit branch-per-task. Others have merge queues that disallow direct `git merge` to main. PRD-Taskmaster commits to a specific feature-branch topology and ignores these alternatives. The 1-branch-per-task and 1-sub-branch-per-subtask multiplication produces O(tasks × subtasks) branches; a 30-task PRD with 5 subtasks each is 180 branches, which the framework treats as routine.

## Implications

- The rollback feature ONLY works against the framework's own tag scheme — projects following different git conventions cannot use it.
- A user with branch-protection on `main` (common in enterprise) will have direct-merge fail; the framework provides no PR-based fallback.
- The framework's "branch per task" pushes a non-trunk-based model into projects that may have explicit policies against it.
- The check-in cadence is task-shaped, not commit-shaped — no atomic-commit discipline within the task. A 6-hour task lands in main as one merge.
- The rollback path destroys all work after the target tag (`git reset --hard`); without the framework's specific tag pattern there's nothing to roll back to.
- Combined with USER-TEST every 5 tasks, the framework produces 5 checkpoint tags per cycle, suggesting commits should land in main with reasonable density.

## Dependencies and Conflicts

### Depends On
- The host project uses git.
- `main` is the trunk branch.
- Direct merges to `main` are allowed.
- The user accepts long-lived feature branches.
- O(tasks × subtasks) branches is operationally fine.

### Conflicts With
- Trunk-based development with feature flags.
- Stacked-PR workflows (Sapling, Graphite).
- Merge-queue gated repositories.
- GitFlow / GitHub Flow alternatives with named branches like `develop`, `release/*`.

### Related Patterns
- Branch-per-task as `behavioral/commit-discipline`.
- Checkpoint tags as named restore points.
- Rollback by tag as `behavioral/recovery`.

### Related Interceptions
- "Stay on feature branch until: All tests pass / Blind-validator passes / Task marked complete" (CLAUDE.md.template:475-478) — behavioral-guardrail against premature merging.

### Theory Linkage
- **quality-theory** (process-correct): the git topology IS part of "good process" — landing per-task with tags is the framework's commit-shape definition.
- **autonomy-theory** (graduated-autonomy): branch-per-task means each task has an isolated workspace, supporting autonomous execution.
