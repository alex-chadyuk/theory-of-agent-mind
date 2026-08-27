# Assumption: An Agent's cwd Reliably Identifies Its Active Task (Per-Worktree Sentinel)

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/hooks/enforce-blocked-actions.js`
- **Lines**: 110-128, 197-270
- **Quote**:
> // Path is OUTSIDE the project root — only allowed if the active task's
> // permittedExternalPaths covers it. The hook resolves "which task is
> // active" by walking up from the tool's cwd (the developer subagent's
> // worktree) to find a per-worktree `.active-task` sentinel; if none
> // is found it falls back to the legacy project-level sentinel.
> //
> // We use cwd here rather than the file_path because external writes
> // sit OUTSIDE `.worktrees/<id>/`, so file_path can never contain a
> // worktree ancestor. The cwd of the subagent always does.

And:

> function findWorktreeSentinel(projectAbs, startFrom) {
>   …
>   // Walk up until the parent of current === worktreesRoot. That makes
>   // current === `<projectAbs>/.worktrees/<id>/`.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md` "Pattern C routing (AISDLC-216)" section
> After resolving the candidate root, the resolver checks for Pattern C: if `<root>/.worktrees/` exists and contains at least one subdirectory, the root is a Pattern C parent and the following routing applies:
> 1. `AI_SDLC_ACTIVE_TASK_ID` env var — if set, routes to `<parent>/.worktrees/<task-id-lower>/`
> 2. Per-worktree `.active-task` sentinels — scans `<parent>/.worktrees/<id>/.active-task`…
> 3. No signal → refuse with the Pattern C error message.

- **File**: `ai-sdlc-plugin/commands/execute.md`, "Hard dependency — per-worktree sentinel (AISDLC-81)" section explains the contract.

## The Assumption

The framework assumes that **the cwd of an agent's tool call is a reliable, semantically meaningful identifier** of which task that agent is working on. The PreToolUse hook never asks the agent which task it serves; it walks up the directory tree from `tool_input.cwd`, looking for an ancestor matching `<project>/.worktrees/<id>/`, and infers task identity from the directory structure. Combined with the per-worktree `.active-task` sentinel (AISDLC-81), this turns the filesystem into the system of record for "who am I working as" — the agent's self-reported identity is never trusted or asked for.

## Why This Is an Assumption

The alternative architectures the framework rejected: (a) ask the agent to declare its task ID on every tool call (assumes LLM honesty + format compliance); (b) inject task ID via the agent's system prompt and trust it not to drift (assumes prompt stickiness across long contexts); (c) thread a session ID through every IPC boundary explicitly (intrusive to the platform). AI-SDLC chose `cwd` as the immutable, OS-enforced, agent-cannot-spoof identifier — because the Claude Code platform exposes `tool_input.cwd` and the OS guarantees it. The assumption is that an agent's working directory tracks its task identity and that subagents cannot escape their worktree to write to another task's worktree without surfacing in the cwd-walk. This is a strong claim: it depends on subagents not running `cd ..` shell commands or absolute-path Edit calls that would invalidate the walk.

## Implications

- Parallel `/ai-sdlc execute` runs share zero mutable state — each session has its own `.worktrees/<id>/.active-task` sentinel and the hook resolves "which task is active" by walking up from the subagent's cwd, so two concurrent runs don't race.
- The PreToolUse hook's `permittedExternalPaths` allowlist is task-scoped: writes outside the worktree are gated by the active task's frontmatter, not a project-wide allowlist. This means cross-repo writes are bound to a specific task's contract.
- The MCP server's project-root resolver uses the same cwd-walk pattern (Pattern C routing in AISDLC-216): writes go to the correct worktree because the resolver infers active-task from cwd, not from anything the agent declares.
- A `.active-task` file is per-worktree, gitignored (AISDLC-155); the legacy project-level sentinel was deprecated specifically because it raced with parallel runs.

## Dependencies and Conflicts

### Depends On
- `ai-sdlc--agent-capability--worktree-isolation-prevents-cross-task-bleed` — worktree isolation is what makes cwd a meaningful task identifier.
- The Claude Code platform faithfully reporting `tool_input.cwd` (verified in the enforce-blocked-actions hook code).
- The OS not allowing agents to spoof their working directory below the OS-enforced inheritance.

### Conflicts With
- Any assumption that an agent's self-reported context (e.g., a task ID in a chat message) is more trustworthy than its observable state.

### Related Patterns
- Per-worktree sentinel pattern (AISDLC-81): each worktree has its own `.active-task` file.
- Pattern-C routing pattern in the MCP server (AISDLC-216): writes are routed by cwd, not by agent assertion.

### Related Interceptions
- `enforce-blocked-actions.js`'s `findWorktreeSentinel` walks up from the tool's cwd.
- `loadPermittedExternalPaths` resolves the active task by cwd before consulting frontmatter.

### Theory Linkage
Linked to the **externalization theory**: the framework externalises agent identity into the filesystem (cwd + sentinel file) rather than trusting in-context state. Also linked to the **error theory**: the framework's modelled failure is "two parallel agents will write to each other's worktrees if identity is in-process" — fixed by binding identity to OS-enforced directory inheritance.
