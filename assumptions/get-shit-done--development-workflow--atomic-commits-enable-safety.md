# Assumption: Per-Task Atomic Commits Enable Safe Autonomous Execution

## Metadata
- **Framework**: get-shit-done
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-executor.md
- **Lines**: 316-354
- **Quote**:
> After each task completes (verification passed, done criteria met), commit immediately.
> Stage task-related files individually (NEVER `git add .` or `git add -A`)

### Supporting Evidence
- **File**: docs/ARCHITECTURE.md, lines 98-99 — "Execution produces atomic commits per task."
- **File**: README.md — "Atomic Git Commits: Each task creates its own commit for bisect-ability."
- **File**: agents/gsd-executor.md, lines 317-319 — Explicit `NEVER git add .` rule, requiring individual file staging.

## The Assumption

GSD assumes that committing after every individual task — not after a plan or phase completes — provides a meaningful safety net for autonomous execution. Each task's commit represents a rollback point, enabling `git bisect` for debugging and `git reset` for recovery. The framework further assumes that individual file staging (never `git add .`) prevents accidental inclusion of unrelated files. This positions git as the primary undo mechanism for autonomous agent actions.

## Why This Is an Assumption

Per-task commits can produce extremely verbose git histories (a single phase with 8 plans of 5 tasks each = 40 commits). Some teams prefer squashed or curated commits that tell a coherent story. The assumption that rollback granularity at the task level is valuable assumes tasks can fail independently — but in practice, a broken task 3 might not be recoverable by reverting to task 2 if task 2 set up state that task 3 was expected to use.

## Implications

Creates the `pr-branch` command to filter out `.planning/` commits for clean PRs. Drives the commit message format (`{type}({phase}-{plan}): {description}`). Enables the `--no-verify` parallel commit pattern where concurrent agents skip pre-commit hooks. Creates the sub-repo commit routing system for multi-repo projects.

## Dependencies and Conflicts

### Depends On
- Git is available and the project is a git repository
- Per-task commit granularity is useful for debugging/rollback
- The `pr-branch` command can clean up the history for PRs

### Conflicts With
- Squash-merge workflows that want curated commit history
- Teams with commit-level CI triggers (40 commits = 40 CI runs)

### Related Patterns
- Atomic commit per task (behavioral pattern)
- Wave-based parallel execution (parallel agents commit independently)

### Related Interceptions
- Parallel commit safety (--no-verify + STATE.md file locking)
- Individual file staging (never `git add .`)
