# Interception: Never Delete Branches

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Branch deletion that destroys reachable artifacts — agent deletes a feature branch as cleanup, losing the commit SHA the attestation envelope was signed against and any in-flight PR's history
- **Delivery Mechanism**: agent-role.yaml blockedActions + hooks + agent prompts
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 30-31
- **Quote**:
> blockedActions:
>   - 'git branch -D*'
>   - 'git branch -d*'

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 132
- **Quote**: "4. **Never delete branches.** No `git branch -D` / `-d`."

## The Interception

### Trigger
Any `git branch -D` or `git branch -d` invocation. The hook regex matches both forms (force-delete and safe-delete).

### Redirect
Hard deny. Branch cleanup is delegated to the merge-time machinery (`delete_branch_on_merge: true` on the repository) and to the `/ai-sdlc cleanup` slash command which sweeps merged worktrees rather than branches.

### Mechanism
Standard multi-layer: agent-role.yaml + PreToolUse + PermissionRequest hooks + agent prompts + SessionStart context. Same chain as never-merge-prs.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent finishes work, merges (blocked, but suppose), deletes the feature branch as cleanup. The DSSE attestation envelope was signed against a commit SHA reachable only from that branch. Verification now fails. Operator must restore the branch from reflog or re-sign.

### How Common Is This Failure
Less common than merge or close, but the framework treats branch-delete as part of the same "agent tidying up the lifecycle" failure family. Investment level is the same five layers.

### Model Specificity
Agents trained on "clean up after yourself" patterns will reach for branch-delete. The rule explicitly prevents this.

## Layering

### Layer Depth
First-order interception. Layered with the merge-time auto-delete (`delete_branch_on_merge: true` on the repo) so the framework provides the *correct* path: branches are deleted when the merge lands, not by the agent.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-merge-prs` — sibling guardrail
- `ai-sdlc--behavioral-guardrail--never-close-prs-or-issues` — sibling guardrail
- `ai-sdlc--failure-mode-countermeasure--cleanup-via-worktree-sweep` — the structural alternative (`/ai-sdlc cleanup`)

### Guards Pattern
Guards the DSSE attestation pattern (which requires the signed SHA to be reachable). Reinforces the human-as-gatekeeper pattern on lifecycle decisions.

### Based On Assumption
Agents over-extend cleanup into destruction. The framework provides a non-destructive alternative (worktree sweep) and reserves branch operations for humans + merge-time automation.

## Effectiveness

### Evidence of Effectiveness
- Five enforcement layers.
- Paired with the worktree-sweep alternative (`/ai-sdlc cleanup`) so the agent has somewhere to redirect cleanup intent.

### Potential Weaknesses
- Regex bypass via wrappers.
- Doesn't protect against `git push origin :branch-name` (push-delete) — that pattern is not in the block list. Note: this is a documented gap worth investigating in deeper analysis.

### Comparable Approaches
Standard. Most frameworks ban branch-delete; AI-SDLC's distinction is the multi-layer enforcement and the explicit alternative path.

## Theory Linkage

Supports **autonomy-theory** at the constant-oversight end for lifecycle-destruction decisions. Reinforces the framework's mechanical-vs-decisional split.
