# Interception: Parallel Runs Via Worktree Isolation (Pattern C, AISDLC-81)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Shared-mutable-state collisions in parallel autonomous execution — without isolation, two `/ai-sdlc execute` runs racing on the same project would conflict on `.active-task`, `.git/config.lock`, the working tree, and produce non-deterministic behaviour
- **Delivery Mechanism**: Pattern C — each `/ai-sdlc execute` runs in `.worktrees/<task-id>/` with per-worktree `.active-task` sentinel + worktree-mutex on `.git/config.lock`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: knowledge-base/frameworks/ai-sdlc.md "Theory of Agent Success"
- **Lines**: 34-35
- **Quote**:
> **Parallelism via worktree isolation (Pattern C).** Each `/ai-sdlc execute` runs in `.worktrees/<task-id>/` with a per-worktree `.active-task` sentinel (`AISDLC-81`); the autonomous orchestrator dispatches multiple workers in parallel under a worktree mutex.

- **File**: ai-sdlc/CLAUDE.md ("Parallel runs")
- **Quote**:
> Each `/ai-sdlc execute` runs in its own Claude Code session with its own per-worktree sentinel. Fan out via `/loop /ai-sdlc execute <task-id>` or multiple terminals — no shared mutable state to race on. Pre-push hook serializes only at push (Step 11); Steps 5-10 run fully in parallel across runs.

## The Interception

### Trigger
A second `/ai-sdlc execute` invocation while a first is still running. Without isolation, the second would overwrite the first's `.active-task`, share the working tree, etc.

### Redirect
Each invocation:
- Creates its own worktree at `.worktrees/<task-id>/`.
- Writes its own `.active-task` sentinel in that worktree.
- Operates entirely within its worktree directory.

The PreToolUse hook resolves the active task by walking up from the tool's cwd to find the per-worktree sentinel — each parallel run sees its own state.

### Mechanism
- `git worktree add .worktrees/<task-id>` creates the isolated worktree.
- Per-worktree `.active-task` sentinel (AISDLC-81 migration from project-level path).
- `pipeline-cli/src/runtime/worktree-mutex.ts` serialises `.git/config.lock` operations.
- Pattern C routing in the MCP server: writes go to the active worktree, not the parent.
- The parent's working tree on `main` is read-only by Pattern C contract.

## Failure Mode Analysis

### What Goes Wrong Without This
Two parallel runs share the same `.active-task` file. Run #2 starts after Run #1 has written its sentinel. Now the hook reads Run #2's task ID for Run #1's tool calls. The `permittedExternalPaths` allowlist applied is wrong. Cross-repo writes succeed or fail incorrectly.

Race conditions on `.git/config.lock` would cause `git worktree add` to fail intermittently. Two simultaneous attempts to write to the same file in the parent would produce undefined behavior.

### How Common Is This Failure
The framework's autonomous orchestrator (RFC-0015) makes parallel runs the *default* operational mode. Investment in worktree isolation is foundational.

### Model Specificity
N/A.

## Layering

### Layer Depth
First-order architectural countermeasure that *enables* the entire parallel-execution pattern. Layered with:
- The per-worktree `.active-task` sentinel resolution (hook-layer)
- The worktree-mutex on `.git/config.lock`
- Pattern C routing in MCP server (parent-read-only contract)
- The pre-push hook's atomic per-worker semantics

### Related Interceptions
- `ai-sdlc--attention-director--worktree-active-task-sentinel-resolution` — the resolution algorithm
- `ai-sdlc--security-countermeasure--permitted-external-paths-allowlist` — per-task scope built on per-worktree state
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — the push-tip defense

### Guards Pattern
Guards the parallel-safety organizational pattern. Reinforces the framework's commitment to scalable autonomous execution.

### Based On Assumption
Parallel execution is the design target, not the exception. Shared state must be replaced with per-actor state at every layer.

## Effectiveness

### Evidence of Effectiveness
- Pattern C is the documented design (project_orchestrator_repo_layout.md, AISDLC-81, AISDLC-216).
- Per-worktree sentinel is the canonical state location.
- Hermetic tests at `enforce-blocked-actions.test.mjs` cover the per-worktree resolution.

### Potential Weaknesses
- Disk space: each worktree is a full checkout.
- The legacy fallback (project-level sentinel) masks bugs during migration.
- Pattern C requires non-bare parent repo + `.worktrees/` directory — incompatible with bare-repo setups.

### Comparable Approaches
Unique. No other analyzed framework has worktree-based parallel safety.

## Theory Linkage

Anchors **organizational/parallel-safety** at the foundational level. Supports **autonomy-theory** in the graduated-autonomy direction: parallel execution at scale requires structural isolation.
