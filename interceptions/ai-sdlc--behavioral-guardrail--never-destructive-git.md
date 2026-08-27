# Interception: Never Run Destructive Git Operations

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Working-tree destruction — agent runs `git reset --hard`, `git checkout -- .`, or `git restore .` and loses uncommitted work, including in-flight verdict files, attestation drafts, or worktree-only sentinels (`.active-task`)
- **Delivery Mechanism**: agent-role.yaml blockedActions + hooks + agent prompts
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 32-34
- **Quote**:
> blockedActions:
>   - 'git reset --hard*'
>   - 'git checkout -- .'
>   - 'git restore .'

- **File**: ai-sdlc-plugin/agents/developer.md (line 134)
- **Quote**: "6. **Never run destructive git operations.** No `git reset --hard`, `git checkout -- .`, `git restore .`."

- **File**: ai-sdlc-plugin/agents/rebase-resolver.md (lines 48-52)
- **Quote**: "Never run destructive git operations outside the rebase flow itself. No `git reset --hard <ref>`, no `git checkout -- .`, no `git restore .` on the working tree. `git rebase --abort` is allowed (it restores the pre-rebase HEAD cleanly)."

## The Interception

### Trigger
Any of three patterns: `git reset --hard*` (any args), `git checkout -- .` (working-tree restore), `git restore .` (modern equivalent). The regex matches case-insensitively and start-anchored.

### Redirect
Hard deny. For rebase recovery, the agent must use `git rebase --abort` (which is NOT blocked because it cleanly restores pre-rebase HEAD without destroying committed work).

### Mechanism
Standard multi-layer chain + an explicit carve-out: `git rebase --abort` is named as the allowed alternative in the rebase-resolver prompt. The framework distinguishes "abort the operation cleanly" (allowed) from "discard uncommitted changes" (forbidden).

## Failure Mode Analysis

### What Goes Wrong Without This
Mid-rebase the agent hits an error, runs `git reset --hard origin/main` to "start fresh." The reset destroys:
- Uncommitted changes (the agent's own work-in-progress).
- The `.active-task` sentinel (per-worktree, gitignored).
- Any verdict file in `.ai-sdlc/verdicts/` not yet committed.
- The attestation envelope draft.

The agent then proceeds, signs an attestation on a stale base, the verifier rejects, the operator has to triage what happened.

### How Common Is This Failure
Agents trained on git workflows know `git reset --hard` as the "get unstuck" tool. Frequency is high enough that the framework treats it as a top-tier block.

### Model Specificity
General. Any model with Bash access will reach for this under pressure.

## Layering

### Layer Depth
First-order with explicit alternative. Meta-layered with `git rebase --abort` being permitted — the framework provides the *correct* abort path so the agent has somewhere to redirect.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — sibling
- `ai-sdlc--failure-mode-countermeasure--rebase-abort-as-safe-rollback` — the structural alternative
- `ai-sdlc--attention-director--worktree-active-task-sentinel-resolution` — the per-worktree state this protects

### Guards Pattern
Guards the per-worktree isolation pattern (Pattern C) — the destructive operations would breach worktree boundaries by wiping working-tree state.

### Based On Assumption
Destructive git operations are a class — they destroy working-tree state irrecoverably. The framework refuses the entire class and provides one structured alternative (`git rebase --abort`).

## Effectiveness

### Evidence of Effectiveness
- Five enforcement layers.
- Explicit alternative articulated (`git rebase --abort` allowed).
- The rebase-resolver agent has dedicated tests covering the abort path.

### Potential Weaknesses
- The patterns don't catch all destructive variants: `git clean -fd`, `git rm -rf`, `git update-ref` are not blocked.
- The patterns are anchored — `(cd /tmp && git reset --hard)` bypasses if the regex requires command-start match.

### Comparable Approaches
Standard pattern. AI-SDLC's distinction is the explicit carve-out for `git rebase --abort` as the safe rollback path.

## Theory Linkage

Supports **error-theory** in the architectural direction: the worktree's filesystem state is load-bearing for governance (attestations, sentinels, verdicts), so the framework defends the working tree as a first-class artifact rather than disposable scratch space.
