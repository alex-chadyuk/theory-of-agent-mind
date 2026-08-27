# Assumption: Parallel Worktree Operations Race on `.git/config.lock`

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `pipeline-cli/src/runtime/worktree-mutex.ts`
- **Lines**: 1-14
- **Quote**:
> /**
>  * In-process mutex for serializing git operations that contend on
>  * `.git/config.lock`.
>  *
>  * AISDLC-241 — when the autonomous orchestrator dispatches >1 task in
>  * parallel, concurrent `git worktree add` / `git worktree remove` /
>  * `git branch -D` calls race on `.git/config.lock`. The fix is an
>  * in-process promise-queue that holds at most one caller at a time and
>  * queues the rest. All callers in the same Node.js process share the
>  * singleton `_globalMutex`; callers in different processes (e.g. two
>  * `cli-orchestrator tick` invocations that somehow overlap) are
>  * additionally protected by a file-based lock at
>  * `.git/.ai-sdlc-worktree-mutex` using advisory fcntl-style semantics
>  * implemented with atomic mkdir.
>  */

### Supporting Evidence
- **File**: `pipeline-cli/src/runtime/worktree-mutex.ts`, Lines 38-47 — 60-second timeout with diagnostic error:
> 'worktree mutex held > 60s — likely a stuck previous tick; investigate `.git/.ai-sdlc-worktree-mutex` mtime'

## The Assumption

AI-SDLC explicitly models a specific environment-adversarial failure: **parallel `git worktree add` / `remove` / `branch -D` operations race on `.git/config.lock`**, and at the autonomous-orchestrator's scale (>1 task in parallel) this race is frequent enough to need a mutex. The framework treats this as a discovered environmental fact (AISDLC-241) and ships an in-process promise queue plus a file-based fallback lock at `.git/.ai-sdlc-worktree-mutex`.

## Why This Is an Assumption

A different framework might treat git's lock files as the source of truth and tolerate spurious lock failures. AI-SDLC instead adds a *higher-level* mutex that serialises the dangerous operations before git's lock is even touched — pre-empting the race. The framework's two-level protection (in-process for same-process callers, file-based for cross-process) is itself an admission that worktrees are not as isolated as one might hope: they share `.git/config`, and that one file is enough to serialise an otherwise parallel pipeline at the dangerous moments. The 60-second timeout with diagnostic message ("likely a stuck previous tick; investigate `.git/.ai-sdlc-worktree-mutex` mtime") shows the framework expects stuck-mutex incidents and gives operators a debug breadcrumb.

## Implications

- `withWorktreeMutex()` wraps every `git worktree add`, `git worktree remove`, and `git branch -D` call.
- `setupWorktreeSignalHandler()` releases the mutex on SIGINT / SIGTERM — handling the operator-killed-mid-orchestrator case.
- The mutex's 60-second timeout converts indefinite hangs into clear errors.
- Parallel `/ai-sdlc execute` runs are safe at the workflow level but serialise at the worktree-add boundary — the framework accepts this throughput limit as the price of shared `.git/` state.
- The mutex is part of `pipeline-cli/src/runtime/`, not buried in step-implementation code — it's a top-level architectural component.

## Dependencies and Conflicts

### Depends On
- `mkdir`-based atomic locks being honest on the operator's filesystem (true for ext4, APFS, NTFS).
- Node.js promise-queue semantics actually serialising callers in the same process.

### Conflicts With
- Frameworks that assume git worktrees are fully isolated (most don't model the config-lock race).

### Related Patterns
- Two-level locking (in-process + file-based) for cross-process safety.
- Timeout-with-diagnostic pattern (60s + descriptive error mentioning lock-file mtime).
- Signal-safe-release pattern (SIGINT / SIGTERM releases the mutex).

### Related Interceptions
- The mutex itself is the structural interception against the race.
- The signal handler is an interception against operator-killed-leave-lock-stuck cases.

### Theory Linkage
Linked to the **threat-model** (environment-adversarial): the framework models the OS / git environment as having a specific race condition under parallel access and structurally pre-empts it. Linked to the **error theory**: the framework's modelled cascade is "shared git state will race under parallel execution" — bounded by the mutex.
