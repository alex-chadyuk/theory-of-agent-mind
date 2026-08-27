# Assumption: Git Is Available, Initialized, and Acceptable as the Rollback Substrate

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 263-267
- **Quote**:
> - **Git policy**: Branch per task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with checkpoint tag
> - **Rollback**: If user says "rollback to task X", run `bash .taskmaster/scripts/rollback.sh X`

### Supporting Evidence
- **File**: prd-taskmaster/.taskmaster/scripts/rollback.sh, Lines 13-22, 39-49 — uses `git tag -l`, `git checkout -b`, `git checkout main`, `git reset --hard "${TAG}"`. Hard-coded `main` branch name.
- **File**: prd-taskmaster/script.py, Lines 762-793 (embedded `_SCRIPT_ROLLBACK`) — same logic; assumes `git` on PATH and that the project is a git repo.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1195-1216 — Sequential mode prompt template explicitly walks through `git checkout -b task-{id}-{slug}`, `git tag -a checkpoint-task-{id}`, `git branch -d`. No alternative VCS supported.
- **File**: prd-taskmaster/script.py, Line 676 — `taskmaster init --yes --store-tasks-in-git --rules=claude` — opts INTO storing tasks in git.

## The Assumption

PRD-Taskmaster assumes the host project is a git repository (or the user is willing to make it one), that `git` is on PATH, that `main` is the trunk branch name, that the user accepts a `git reset --hard` operation as a reasonable rollback primitive (with a backup branch as the only safety net), and that one branch + one checkpoint tag per task is an appropriate granularity. There is no support for jj, mercurial, sapling, or non-VCS rollback (e.g. file snapshots).

## Why This Is an Assumption

A framework that did not assume git would either provide its own snapshot system (file copies, sqlite-backed history, content-addressable store) or treat rollback as out of scope. PRD-Taskmaster instead makes git both the checkpoint substrate AND the destructive-action target, which is a strong commitment. The trunk branch is hardcoded to `main` (rollback.sh:42 — `git checkout main` after creating the backup branch); projects on `master`, `trunk`, `develop`, or `dev` would silently break.

## Implications

- Non-git projects cannot use the rollback feature (and the per-task branching workflow more broadly).
- Projects with a non-`main` default branch will have rollback fail or rollback to the wrong place.
- `git reset --hard` to a tag is destructive; the safety net is a backup branch (`rollback-backup-<ts>`) which itself can be lost if the working tree had untracked files (no `git stash` step).
- The framework's USER-TEST cadence implicitly assumes that 5 tasks of work can be rolled back at the tag level, not sub-task granularity.
- The "branch per task, sub-branch per subtask" pattern produces O(N) branches; for a 40-task PRD with 5 subtasks each that's ~200 branches — git can handle it but the human cannot.

## Dependencies and Conflicts

### Depends On
- Project is a git repo.
- `git` on PATH.
- Trunk branch is named `main`.
- Working tree is clean enough that hard-resetting won't lose unrelated work.
- User accepts destructive history operations as routine.

### Conflicts With
- Frameworks that treat git as orthogonal to the agent's job and leave commits to the user.
- VCS-agnostic frameworks (jj, mercurial, sapling).
- Projects with branch protection on `main` that disallow direct merges.

### Related Patterns
- Branch-per-task / sub-branch-per-subtask granularity.
- Checkpoint tags as named restore points (`checkpoint-task-NNN`).
- Backup-branch-before-destructive-action safety pattern.

### Related Interceptions
- `rollback.sh` interactive `yes/no` prompt before `git reset --hard`.
- "Available checkpoints" listing (rollback.sh:18-19) when the requested tag does not exist — fails loudly.

### Theory Linkage
- **error-theory** (architectural): rollback is treated as a recoverable architectural primitive, not as a psychological failure mode of the agent.
- **autonomy-theory** (graduated-autonomy): the framework grants the agent permission to run destructive git commands, but only behind a user-typed "rollback to task X" trigger plus a `yes` confirmation.
