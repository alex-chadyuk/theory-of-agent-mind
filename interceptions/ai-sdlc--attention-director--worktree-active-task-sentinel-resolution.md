# Interception: Worktree `.active-task` Sentinel Walks Up From cwd

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Cross-worktree allowlist confusion — parallel `/ai-sdlc execute` runs each have different `permittedExternalPaths`, but a single project-level sentinel would force them to race; the hook needs to discover the correct active task per worktree
- **Delivery Mechanism**: hook walks up from tool's cwd to find `<projectRoot>/.worktrees/<id>/.active-task` (per-worktree sentinel)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/enforce-blocked-actions.js
- **Lines**: 181-270
- **Quote**:
> Read the active task ID. Resolution order (AISDLC-81):
>   1. Per-worktree sentinel: walk `searchFrom` up looking for an ancestor
>      `<projectRoot>/.worktrees/<id>/` and read its `.active-task`. This
>      lets parallel `/ai-sdlc execute` runs each have their own active
>      task without racing on a project-level file.
>   2. Project-level sentinel `<projectRoot>/.worktrees/.active-task`
>      (legacy fallback, retained for one release ...)
>   3. `AI_SDLC_ACTIVE_TASK_ID` env var ...

## The Interception

### Trigger
The hook needs to resolve "which task is active" when checking `permittedExternalPaths` for cross-repo writes. Triggered on every `Write` or `Edit` tool call targeting a path outside the project root.

### Redirect
Three-fallback resolution chain:
1. Walk up from tool cwd looking for `.worktrees/<id>/.active-task` — this is the canonical per-worktree path written by `/ai-sdlc execute` Step 4.
2. Legacy fallback: `.worktrees/.active-task` at project root (deprecated, slated for removal).
3. Env-var fallback: `AI_SDLC_ACTIVE_TASK_ID` for tests / external tooling.

The result is fed to `loadPermittedExternalPaths` which reads the task file's frontmatter.

### Mechanism
Synchronous filesystem walk via `dirname(current)` loop. Bounded: stops at projectRoot or filesystem root. Restricted: only matches direct children of `.worktrees/`, so nested `.worktrees/<id>/sub/` correctly resolves up to `.worktrees/<id>/`.

## Failure Mode Analysis

### What Goes Wrong Without This
Two parallel runs `/ai-sdlc execute AISDLC-68` and `/ai-sdlc execute AISDLC-72` share a project-level `.active-task` file. Run #2 writes the file with `AISDLC-72`. Run #1 then tries to Write to a sibling-repo path allowed by AISDLC-68 only. The hook reads the project-level file → sees `AISDLC-72` → AISDLC-72's allowlist doesn't include the path → deny. Run #1's legitimate write fails.

The per-worktree sentinel approach gives each parallel run its own state.

### How Common Is This Failure
The framework's autonomous orchestrator (RFC-0015) makes parallel runs the common case. Without per-worktree resolution, parallelism would be unsafe.

### Model Specificity
N/A — this is hook-layer state resolution.

## Layering

### Layer Depth
First-order attention-director with three-fallback chain. Meta-layered with `Pattern C routing` in the MCP server: the MCP server uses the same per-worktree sentinel to route task_create and task_edit writes.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--blocked-paths-glob-deny` — the consumer of the resolved allowlist
- `ai-sdlc--security-countermeasure--permitted-external-paths-allowlist` — the security context
- `ai-sdlc--failure-mode-countermeasure--parallel-runs-via-worktree-isolation` — the broader pattern

### Guards Pattern
Guards the parallel-runs pattern (Pattern C). Reinforces the no-shared-mutable-state invariant — each worktree owns its sentinel.

### Based On Assumption
Filesystem walks are cheap; shared mutable state is expensive. The framework chooses per-worktree state at the cost of one filesystem walk per hook invocation.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-81 documents the design and migration path.
- Three-fallback chain handles tests, legacy, and current code paths.
- Hermetic test at `enforce-blocked-actions.test.mjs`.

### Potential Weaknesses
- Filesystem walk has bounded cost but is O(depth) — extremely deep worktree paths could be slow.
- Race condition possible if a worktree is created/destroyed mid-walk (rare).
- The legacy fallback masks bugs in the per-worktree path during the migration window.

### Comparable Approaches
PRD-Taskmaster uses similar `.taskmaster/` sentinels but doesn't have a walk-up resolution. AI-SDLC's distinction is the walk-up algorithm that enables parallel-runs.

## Theory Linkage

Supports **error-theory** at the architectural level: parallel runs need per-actor state, not shared state. Supports **organizational/parallel-safety** at the pattern level: file ownership is per-worktree, not global.
