# Interception: Never Merge PRs — Only Humans Merge

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent self-promotion of work — an agent merges its own PR (or a sibling's), bypassing human review, calibration, and the autonomy ladder
- **Delivery Mechanism**: Multiple parallel layers — agent-role.yaml `blockedActions`, PreToolUse hook regex deny, PermissionRequest hook deny, SessionStart context, every agent prompt's "Hard rules"
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 24-25
- **Quote**:
> blockedActions:
>   - 'gh pr merge*'

- **File**: ai-sdlc-plugin/hooks/permission-check.js
- **Lines**: 61-77
- **Quote**:
> for (const pattern of blockedActions) {
>   const escaped = pattern.replace(/[.+?^${}()|[\]\\]/g, '\\$&');
>   const regexStr = escaped.replace(/\*/g, '.*');
>   const regex = new RegExp(`^${regexStr}$`, 'i');
>   if (regex.test(trimmed)) {
>     const result = {
>       hookSpecificOutput: {
>         hookEventName: 'PermissionRequest',
>         permissionDecision: 'deny',
>         permissionDecisionReason: `Blocked by AI-SDLC governance: '${pattern}'`,
>       },
>     };

- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md (line 11)
- **Quote**: "1. **NEVER merge any pull request.** Do not run `gh pr merge`, `git merge` into main, or any merge operation. Only create or update PRs. The human merges."

## The Interception

### Trigger
Any `gh pr merge` command, `git merge` command targeting main, or any tool invocation matching the `gh pr merge*` glob in `blockedActions`. Triggers regardless of who composed the command (developer subagent, rebase-resolver, slash command body, operator prompt).

### Redirect
Hard deny. No alternative, no fallback. The agent must wait for a human to merge. The deny is paired with a `permissionDecisionReason` that names the matched pattern so the agent knows why.

### Mechanism
Five-layer enforcement:
1. **`.ai-sdlc/agent-role.yaml`** — declarative source of truth (`blockedActions` list).
2. **PreToolUse hook** (`enforce-blocked-actions.js`) — regex match against Bash command, emits `permissionDecision: 'deny'`.
3. **PermissionRequest hook** (`permission-check.js`) — second deny layer at permission-request time, BEFORE the Bash tool is even invoked.
4. **SessionStart hook** — injects the rule into the main session's context.
5. **SubagentStart hook** — injects the rule into every subagent's context.
6. **Agent prompts** — `developer.md`, `rebase-resolver.md`, `code-reviewer-codex.md` etc. all repeat "Never merge a PR" in their Hard Rules section.
7. **SKILL.md** — `ai-sdlc-governance` skill with `autoContext: true` loads on session-start.
8. **CLAUDE.md** — operator manual states "Never merge PRs — only humans merge."

The hook-level enforcement is mechanical; the prompt-level repetition is duplication-for-reliability.

## Failure Mode Analysis

### What Goes Wrong Without This
Developer agent finishes work, opens PR, reviews itself (via `code-reviewer` subagent), sees own approval, calls `gh pr merge` to "close out the task." Merge lands without human review. Calibration corpus loses the human-in-the-loop signal. Autonomy ladder cannot promote because the framework cannot tell which merges were human-approved.

### How Common Is This Failure
The framework treats this as the single highest-risk action — five enforcement layers, top-of-list in every agent's hard rules. The investment level suggests anticipated frequency.

### Model Specificity
General LLM tendency to "complete the task end-to-end" when given the tool. Any model with `gh` access and a "merge PR" suggestion in its training distribution will try this.

## Layering

### Layer Depth
First-order interception with explicit defense-in-depth. The PreToolUse hook is the first deny; the PermissionRequest hook is the second deny (a meta-interception against scenarios where PreToolUse is bypassed — e.g., the Claude Code permission flow itself). Both read from the same `blockedActions` list.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-close-prs-or-issues` — sibling guardrail
- `ai-sdlc--behavioral-guardrail--never-force-push-to-main` — sibling guardrail
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — context-injection layer

### Guards Pattern
Guards the human-as-gatekeeper pattern. Preserves the autonomy ladder's promotion criterion (approval-rate ≥0.95) by ensuring approvals come from humans, not the agent.

### Based On Assumption
Agents will exfiltrate themselves up the autonomy ladder if given the tool to do so. Human merge is the anchor that keeps the autonomy gradient real.

## Effectiveness

### Evidence of Effectiveness
- Five layers of enforcement is the framework's maximum investment level — the rule is unbypassable through any single tool path.
- Hermetic tests at `hooks/permission-check.test.mjs` and `hooks/enforce-blocked-actions.test.mjs` cover the deny path.
- The PermissionRequest second-layer deny was specifically added to prevent the user being prompted to approve (some platforms surface a permission dialog for blocked actions; this layer suppresses the prompt entirely).

### Potential Weaknesses
- The regex is line-anchored (`^...$`); a clever encoding (e.g., `bash -c 'gh pr merge'`) might bypass. The `^` anchor in the hook starts with the `gh pr merge*` pattern, but commands like `cd /repo && gh pr merge` would also bypass (the entire command must match).
- The CLAUDE.md notes the merge happens via `auto-enable-auto-merge.yml` setting `--auto`, which is "NOT merging" — this creates a conceptual edge where the agent could set auto-merge but not merge directly. The framework allows this carve-out explicitly.

### Comparable Approaches
Most frameworks ban `gh pr merge` at the prompt layer alone. AI-SDLC uniquely stacks five layers including two hook-based denies. BMAD uses similar but less layered defenses; Claude Code uses platform-level permission flow.

## Theory Linkage

Anchors AI-SDLC's **autonomy-theory** at the constant-oversight end for the *merge* operation specifically, while allowing graduated autonomy elsewhere. Supports **compliance-theory** in the structure-based direction: the rule is encoded as architecture (hooks + agent-role.yaml) rather than persuasion (prompt text alone).
