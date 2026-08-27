# Assumption: Task Lifecycle Is a Filesystem State Machine (tasks/ → completed/)

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Backlog Workflow > Done semantics" section
- **Quote**:
> All paths: task file is moved to `backlog/completed/` in the originating PR's own diff via the `scripts/check-task-moved.sh` pre-push hook (AISDLC-220). The hook detects `(AISDLC-N)` in any commit subject in the push range, invokes the AISDLC-203 atomic helper, and commits the move as a chore commit — so the lifecycle close lands atomically with the work commit in the same PR.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md` — task lifecycle:
> - **Create-before-execution**: when a plan spans multiple tasks, create them ALL before dispatching.
> - **Claim on start**: status → `In Progress` (auto by `/ai-sdlc execute`).
> - **Complete = TWO steps**: `mcp__backlog__task_edit` (status, ACs, finalSummary) + `mcp__backlog__task_complete` (moves file). File location is source of truth.

- **File**: `scripts/check-task-moved.sh` (named in framework report and CLAUDE.md).

- **File**: `pipeline-cli/src/steps/04-flip-status.ts` (named in framework report; flips status to `In Progress`).

## The Assumption

The framework treats task lifecycle as a filesystem state machine where **directory location IS state**: `backlog/tasks/<id>.md` is open work, `backlog/completed/<id>.md` is closed work. The transition is a `git mv`, and the pre-push hook enforces it. The framework rejects database/API-driven task state in favour of filesystem state. "File location is source of truth" is the canonical phrasing.

## Why This Is an Assumption

The alternative is database-backed task tracking (GitHub Projects, Linear, Jira, an internal SQLite), where state is queried via API rather than read off the filesystem. AI-SDLC explicitly chose filesystem state — `backlog.md` adapter binding is filesystem-based; the GitHub adapter is bound through `adapter-binding.yaml` but the *internal canonical form* is markdown files in directories. The bet: filesystem state is auditable, diff-able, version-controlled, and survives without a server. It also means task lifecycle changes show up in PR diffs, which the pre-push hook can validate. The downside (no live cross-repo task queries without filesystem scan) is accepted because the framework's autonomous orchestrator operates inside the repo's working tree anyway.

## Implications

- The pre-push hook `check-task-moved.sh` auto-moves the file from `tasks/` to `completed/` when a commit subject references `(AISDLC-N)` — preventing the "task closed in chat, file still in tasks/" failure.
- The MCP `task_complete` tool is implemented as a file move plus frontmatter edit, not a database update.
- Task creation in Pattern-C projects requires routing (AISDLC-216) — because the parent's working tree is read-only, the framework routes writes to the worktree.
- A task being in the wrong directory is a *gate-level* failure — the pre-push hook fails the push and tells the operator "re-run git push" after auto-fixing.
- `.husky/pre-push` order is load-bearing: task-move MUST run before attestation-sign, because the attestation's `contentHashV4` binds `{path, headBlobSha}` per file (move-after-sign would invalidate the envelope).

## Dependencies and Conflicts

### Depends On
- Git's tree-move operations being atomic and conflict-free.
- The pre-push hook's commit-subject scan correctly identifying `(AISDLC-N)` references.

### Conflicts With
- Database-backed task systems where state is opaque to git.
- Multi-user task systems where two operators could race on the same task file.

### Related Patterns
- Filesystem-as-state-machine pattern.
- Pre-push-hook-as-state-enforcer pattern.
- Atomic-lifecycle-with-work-commit pattern (the task move lands in the SAME PR as the work commit).

### Related Interceptions
- `check-task-moved.sh` auto-moves the file and refuses the push until re-run — an interception against "completed work, uncompleted task file" drift.
- The pre-commit "backlog drift gate" checks every reference in task frontmatter resolves.

### Theory Linkage
Linked to the **externalization theory**: AI-SDLC externalises task state into the filesystem rather than a database — cognition (about what's open / closed) is in the directory listing, not in the agent's context. Linked to the **quality theory**: lifecycle closure is process-correct and observable via filesystem audit.
