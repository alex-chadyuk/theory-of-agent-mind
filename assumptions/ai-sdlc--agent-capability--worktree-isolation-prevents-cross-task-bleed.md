# Assumption: Git Worktree Isolation Is Sufficient to Prevent Cross-Task Bleed

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 120-126
- **Quote**:
> ## Your environment
>
> - Your cwd is a git worktree at `.worktrees/<task-id>/` checked out on a feature branch off `origin/main`.
> - The active task ID is in `AI_SDLC_ACTIVE_TASK_ID` (already exported when you were spawned).
> - The task description, acceptance criteria, references, and `permittedExternalPaths` are in your initial prompt.
> - The PreToolUse hook will refuse `Write`/`Edit` on `.ai-sdlc/**`, `.github/workflows/**` and any path outside the worktree that isn't in `permittedExternalPaths`. Don't try to bypass it — it's a hard governance rule.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md`, "Parallel runs" section
> Each `/ai-sdlc execute` runs in its own Claude Code session with its own per-worktree sentinel. Fan out via `/loop /ai-sdlc execute <task-id>` or multiple terminals — no shared mutable state to race on. Pre-push hook serializes only at push (Step 11); Steps 5-10 run fully in parallel across runs.

- **File**: `pipeline-cli/src/runtime/worktree-mutex.ts`, lines 1-34 — the framework still adds an in-process mutex for git-config-lock races, acknowledging that worktrees share `.git/config`.

## The Assumption

AI-SDLC assumes that running each task in its own `git worktree` at `.worktrees/<task-id>/` provides sufficient state isolation for parallel agentic execution. The framework dispatches multiple developer subagents concurrently and expects that, because each has its own checkout, working directory, and branch, they cannot meaningfully interfere with each other — modulo a single known sharing point (`.git/config.lock`) which is patched with an explicit mutex.

## Why This Is an Assumption

Alternatives include (a) full container isolation per task, (b) separate clones of the repo per task (no shared `.git/`), (c) serialised execution to sidestep parallelism. Worktrees are the cheapest of these options but they share a single `.git/` directory, a single `.git/config`, a single ref store, and a single object database. AI-SDLC assumes that the only contention point that matters in practice is `.git/config.lock` (patched in AISDLC-241 via `worktree-mutex.ts`), and that ref-creation, packfile-write, and reflog contention either don't surface or don't matter. This is a calibrated bet against the inherent parallelism risk of shared git state — calibrated because the framework had to add a mutex post-hoc once it surfaced.

## Implications

- The Step 0-15 pipeline can dispatch multiple developer subagents in parallel without expensive process / container isolation.
- The framework's parallelism story is "per-Claude-Code-session" — each `/ai-sdlc execute` invocation runs in its own session and gets its own worktree; concurrency is achieved at the session level, not the OS level.
- The PreToolUse hook does NOT have to scan for "is another agent currently in this worktree?" because worktree-per-task makes the question moot.
- The framework had to retrofit a worktree mutex (`runtime/worktree-mutex.ts`, "AISDLC-241 — when the autonomous orchestrator dispatches >1 task in parallel, concurrent `git worktree add` / `git worktree remove` / `git branch -D` calls race on `.git/config.lock`") — showing the assumption broke once parallelism scaled past serial execution.
- Pre-push hook is the single serialisation point — Steps 5-10 are fully parallel; Step 11 (push) is serialised by remote-git semantics.

## Dependencies and Conflicts

### Depends On
- Git worktrees correctly isolating working-tree state per checkout (a platform property).
- The single-mutex assumption holding for all observed git-config contention modes.
- `ai-sdlc--agent-capability--cwd-walk-resolves-active-task` — without cwd-walk, worktrees alone don't give per-task identity.

### Conflicts With
- Any framework that runs subagents in a single shared working tree (most non-AI-SDLC Claude Code patterns).

### Related Patterns
- Pattern C orchestrator-repo layout (parent repo's working tree is read-only; all edits in `.worktrees/<id>/`).
- Per-worktree sentinel `.active-task` for identity (AISDLC-81).
- Worktree-mutex pattern (AISDLC-241): in-process queue + file-based lock at `.git/.ai-sdlc-worktree-mutex`.

### Related Interceptions
- `withWorktreeMutex()` in `pipeline-cli/src/runtime/worktree-mutex.ts` serialises the dangerous git operations.
- `setupWorktreeSignalHandler()` releases the mutex on SIGINT / SIGTERM — defensive against operator-killed parallel runs.

### Theory Linkage
Linked to the **autonomy theory**: parallel autonomous execution is only safe if the units of work are demonstrably isolable. AI-SDLC chose worktrees as the unit and accepts the trickle of shared-state bugs (mutex retrofits) as the cost of that choice. Linked to the **error theory**: the framework's modelled cascade is "shared git state will race" — bounded by mutex + serialised push.
