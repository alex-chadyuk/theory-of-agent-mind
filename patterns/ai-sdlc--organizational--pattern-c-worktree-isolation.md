# Pattern: Pattern-C Worktree Isolation with Sentinel Routing

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: parallel-safety
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CLAUDE.md (Pattern C routing section)
- **Lines**: in CLAUDE.md "Pattern C routing (AISDLC-216)"
- **Quote**:
> In Pattern C (non-bare parent repo + `.worktrees/<task-id>/` isolates), the parent's working tree is **read-only**. The MCP server starts from the parent's cwd and `process.cwd()` resolves to the parent root — without extra routing, writes would accumulate as untracked debris in the parent rather than landing in the correct worktree.
>
> After resolving the candidate root, the resolver checks for Pattern C: if `<root>/.worktrees/` exists and contains at least one subdirectory, the root is a Pattern C parent and the following routing applies:
>
> 1. **`AI_SDLC_ACTIVE_TASK_ID` env var** — if set, routes to `<parent>/.worktrees/<task-id-lower>/`
> 2. **Per-worktree `.active-task` sentinels** — scans `<parent>/.worktrees/<id>/.active-task` … When multiple worktrees have sentinels (parallel runs), the most-recently-modified one wins.
> 3. **No signal → refuse** with the Pattern C error message.

### Additional Occurrences

**Sentinel write** (`commands/execute.md` lines 281-287):
> ```bash
> echo "$TASK_ID" > "$WORKTREE_PATH/.active-task"
> ```
> The sentinel lives **inside the worktree** (at `.worktrees/<task-id-lower>/.active-task`), not at the project-level `.worktrees/.active-task` path used by older versions. This is the canonical source of truth for "which task is active for this worktree." The hook walks up from the developer subagent's cwd to find this file, so each parallel `/ai-sdlc execute` run (in its own Claude Code session) has its own sentinel without racing the others.

**Worktree mutex** (`pipeline-cli/src/runtime/worktree-mutex.ts`): prevents `.git/config.lock` races during concurrent `git worktree add`.

**Parallel runs note** (`commands/execute.md` line 291):
> **Parallel runs are safe.** Multiple `/ai-sdlc execute` invocations can run concurrently against the same project root (each in its own Claude Code session), including with cross-repo writes — each invocation reads/writes its own per-worktree sentinel.

**PreToolUse hook** (`enforce-blocked-actions.js`): walks up from the tool's cwd to find `.active-task` sentinel, reads the task frontmatter's `permittedExternalPaths` allowlist for cross-repo writes.

**Step 15 cleanup** (`commands/execute.md` line 1049):
> ```bash
> rm -f "$WORKTREE_PATH/.active-task"
> ```
> Always remove the per-worktree active-task sentinel — without this a future invocation reading the worktree could see a stale active task.

## Pattern Description

The framework runs all task execution in **isolated git worktrees** under `.worktrees/<task-id-lower>/` rather than in the parent repository's working tree. The parent's working tree is **read-only by contract** for active tasks — all edits land in the per-task worktree.

Each worktree carries a **per-worktree sentinel file** `.active-task` containing the task ID. The sentinel:

1. **Is written at Step 4** (`echo "$TASK_ID" > "$WORKTREE_PATH/.active-task"`)
2. **Is read by hooks**: the PreToolUse `enforce-blocked-actions.js` walks up from the tool's cwd to find the sentinel, resolves the task's `permittedExternalPaths` allowlist, and applies that to cross-repo writes
3. **Is read by the MCP server**: when multiple worktrees exist (Pattern C parallel runs), the resolver picks the most-recently-modified sentinel as the active task
4. **Is deleted at Step 15** as the closing bracket of the implicit try/finally started at Step 4

The pattern enables **parallel-by-default execution**: each `/ai-sdlc execute` invocation runs in its own Claude Code session with its own worktree and its own sentinel. There is **zero shared mutable state to race on** during Steps 5-10. Only the pre-push hook serialises (Step 11), and only at the moment of push.

The `AI_SDLC_ACTIVE_TASK_ID` environment variable is an alternative routing channel for cases where Claude Code is launched into a multi-worktree project manually.

## Underlying Theory

The framework's belief: **parallel-safety should be achieved by construction (file ownership) rather than by lock-based coordination.** Without worktree isolation:

- Concurrent task runs would compete for the parent's working tree
- A single git index can only be in one state, so two `git add` operations would race
- Untracked debris from one run would interfere with another's `git status` inference
- Shared mutable state (e.g., a project-level `.active-task` file) would require locking, which the framework explicitly rejects

The pattern reflects a strong commitment to **fan-out without coordination**: the framework expects operators to run `/loop /ai-sdlc execute <task-id>` against many tasks simultaneously, and the design accommodates this without serialisation overhead.

The sentinel's **most-recently-modified-wins** semantics on parallel reads is calibrated: when the MCP server can't tell which task is "the current one" (multiple worktrees, no env var), it picks the freshest sentinel — a sensible default when the operator just opened the multi-worktree project and started typing into one of them.

The deletion at Step 15 (try/finally) prevents **stale sentinel pollution** — a future invocation reading the worktree wouldn't accidentally inherit a previous task's active state.

## Mechanism

### Structure

```
Step 3: git worktree add .worktrees/<task-id-lower> -b <branch> origin/main
Step 4: echo "$TASK_ID" > .worktrees/<task-id-lower>/.active-task
        + task_edit status: In Progress

Steps 5-10 (parallel-safe across runs):
  Each /ai-sdlc execute invocation operates in its own .worktrees/<id>/
  Each invocation reads its own .active-task sentinel
  PreToolUse hook walks up from agent cwd → finds the right sentinel
  MCP server picks most-recently-modified sentinel when ambiguous

Step 11 (push serialised):
  .husky/pre-push uses flock-based lock to serialise concurrent pushes

Step 15 (cleanup):
  rm -f .worktrees/<id>/.active-task
  [implicit try/finally — runs even on failure/escalation]
```

### Enforcement

- `.gitignore` includes `.active-task` so the sentinel is per-worktree-local, not committed
- `worktree-mutex.ts` serialises concurrent `git worktree add` to prevent `.git/config.lock` races
- The MCP server (`mcp-server/src/lib/resolve-project-root.ts`) implements the Pattern C routing logic
- The PreToolUse hook walks up the cwd tree to find the sentinel — no path hardcoding
- Step 0.5 (auto-sync) catches untracked files in the parent that escaped worktree isolation
- The husky pre-push hook serialises only at push, not during Steps 5-10
- Step 15 cleanup is documented as mandatory ("Treat it as a try/finally — if anything fails between here and Step 15, still delete")

### Variations

- **Single worktree** (single `/ai-sdlc execute` run): standard sentinel writing
- **Parallel worktrees** (`/loop /ai-sdlc execute`): each invocation has its own session + sentinel; MCP server resolves by most-recent
- **Manual operator launch** (Claude Code in multi-worktree project): `AI_SDLC_ACTIVE_TASK_ID` env var routes explicitly
- **Pattern C parent vs. simple repo**: if `<root>/.worktrees/` doesn't exist, framework operates in a non-Pattern-C single-tree mode

## Cross-References

### Relies On Assumptions
- Git worktrees are reliable enough for concurrent operation
- File-system-level isolation (per-worktree sentinel) is more robust than process-level coordination (locks)
- Most-recently-modified-wins is a sensible default for ambiguous reads
- The pre-push hook is the only step that needs serialisation

### Protected By Interceptions
- `enforce-blocked-actions.sh` denies writes outside the worktree (unless `permittedExternalPaths`)
- `worktree-mutex.ts` prevents `.git/config.lock` races
- Step 0.5 (`00-5-sync-parent.ts`) catches leaked untracked files in the parent
- Step 15 cleanup is on the try/finally path

### Composes With Patterns
- `ai-sdlc--organizational--orchestrator-reconciliation-loop` (orchestrator dispatches parallel workers)
- `ai-sdlc--organizational--admission-filter-chain` (AlreadyInFlight filter checks for sentinel + open PR)
- `ai-sdlc--behavioral--rebase-before-push-mandatory` (parallel-safety requires fresh rebase before push)
- `ai-sdlc--organizational--mcp-pattern-c-routing`

### Instances Across Frameworks
- **BMAD** `bmad--organizational--parallel-safety-via-isolation.md` — analogous isolation but uses a different mechanism (file ownership by sprint)
- **PRD-Taskmaster** `prd-taskmaster--organizational--parallel-safety-via-branch-isolation.md` — branch-based isolation, no worktree separation
- **Claude Code** has no autonomous orchestrator pattern requiring this
- **Spec Kit** does not have a parallel-execution surface

### Theory Linkage
Serves **error-theory** (architectural side): the framework treats race conditions as the fundamental architectural risk in parallel execution and engineers worktree isolation as the by-construction defence. Also serves **autonomy-theory** (graduated-autonomy): the worktree boundary is what makes per-task autonomy safe — each agent operates inside its own isolate.

## Economic Attributes
- **Cost Tier**: low (one `git worktree add` + one sentinel write per task)
- **When to Skip**: simple-repo mode (no `.worktrees/`) operates in-tree without Pattern C routing
- **Tradeoff**: gains parallel-by-default execution at the cost of disk space (one worktree per active task) and Step 0/15 cleanup discipline
