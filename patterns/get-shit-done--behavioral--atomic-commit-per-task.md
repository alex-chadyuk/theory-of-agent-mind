# Pattern: Atomic Commit Per Task

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-executor.md
- **Lines**: 316-354
- **Quote**:
> After each task completes (verification passed, done criteria met), commit immediately.
> Stage task-related files individually (NEVER `git add .` or `git add -A`)

### Additional Occurrences
- **agents/gsd-executor.md**, lines 325-334 — Commit type taxonomy: feat, fix, test, refactor, chore.
- **agents/gsd-executor.md**, lines 336-340 — Sub-repo commit routing for multi-repo projects.
- **docs/ARCHITECTURE.md**, lines 98-99 — "Execution produces atomic commits per task."

## Pattern Description

Every task within a plan produces its own git commit immediately upon completion. Files are staged individually (never `git add .`) to prevent accidental inclusion of unrelated changes. Commits follow a structured format (`{type}({phase}-{plan}): {description}`) and include key changes as bullet points. The commit hash is recorded for the SUMMARY.md file, creating a traceable link between plan tasks and git history.

## Underlying Theory

Atomic commits provide fine-grained rollback points during autonomous execution. If task 5 of 8 fails, the agent or user can revert to the state after task 4 without losing tasks 1-3. Individual file staging prevents "contamination" — unrelated generated files, temp files, or accidental changes from being committed. The structured commit format enables `git log --oneline` to show a readable audit trail of what the agent did and when.

## Mechanism

### Structure
1. Execute task
2. Verify task completion (done criteria met)
3. `git status --short` to see modified files
4. Stage files individually: `git add src/file1.ts src/file2.ts`
5. Commit with structured message: `feat(01-02): implement user auth`
6. Record commit hash for SUMMARY.md
7. Check for untracked files — commit if intentional, .gitignore if generated

### Enforcement
- **Prompt text**: Executor agent instructions mandate per-task commits
- **Format**: Structured commit message format with type, phase-plan, description
- **Prohibition**: Explicit NEVER for `git add .` and `git add -A`

### Variations
- **Single repo**: Standard git commit
- **Multi-repo (sub_repos)**: `gsd-tools commit-to-subrepo` routes files to correct sub-repo
- **TDD tasks**: Three commits per task (RED test, GREEN implementation, REFACTOR cleanup)

## Cross-References

### Relies On Assumptions
- Per-task atomic commits enable safe autonomous execution
- Git provides reliable rollback
- Fine-grained commit history is valuable

### Protected By Interceptions
- Individual file staging prohibition (never `git add .`)
- Parallel commit safety (--no-verify for concurrent agents)

### Composes With Patterns
- Wave-based parallel execution (parallel agents commit independently)
- Checkpoint pause protocol (commits happen before checkpoints)
- Gap closure cycle (gap fix commits are also atomic)

### Instances Across Frameworks
- Superpowers framework uses git worktrees for isolation but doesn't mandate per-task commits — it commits at the plan/skill level.
