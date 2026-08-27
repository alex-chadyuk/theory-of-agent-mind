# Interception: Never Close Issues or PRs

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent self-cleanup that loses operator visibility — agent closes an issue or PR to "tidy up" backlog state, destroying audit trail and pre-empting the human's decision about whether the work is actually done
- **Delivery Mechanism**: `agent-role.yaml` blockedActions + PreToolUse/PermissionRequest hooks + every agent prompt's Hard Rules + SessionStart + SKILL.md
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 28-29
- **Quote**:
> blockedActions:
>   - 'gh pr close*'
>   - 'gh issue close*'

- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md (line 13)
- **Quote**: "3. **NEVER close issues or PRs.** Do not run `gh pr close` or `gh issue close`. The human decides what to close."

- **File**: ai-sdlc-plugin/agents/developer.md (line 131)
- **Quote**: "3. **Never close PRs or issues.** No `gh pr close`, `gh issue close`."

## The Interception

### Trigger
Any `gh pr close` or `gh issue close` invocation. Matches case-insensitively via the hook regex anchored to start of command.

### Redirect
Hard deny. Agent must leave the close decision to the operator. No fallback path — the framework treats "should this be closed" as fundamentally a human-judgment question (vs. "is this work done" which is a structural question answered by the autonomy ladder).

### Mechanism
Same multi-layer chain as `never-merge-prs`: agent-role.yaml + PreToolUse + PermissionRequest + SessionStart + SubagentStart + agent prompts + SKILL.md + CLAUDE.md. The duplication-for-reliability pattern.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent completes work, observes that the issue is "done," closes it. But:
- The issue may have follow-up work the agent didn't see.
- Closing destroys the linkage between the issue and any future bug reports about the same area.
- The human may have wanted to comment / triage / re-route before close.

The framework treats issue closure as semantically distinct from completion: completion is mechanical (task file moves to `backlog/completed/`); closure is decisional (human-only).

### How Common Is This Failure
Common for agents trained on "complete the workflow" patterns — close-on-done is the natural next step. The investment in five enforcement layers reflects expected frequency.

### Model Specificity
General. Any agent with `gh` tool access trained on GitHub workflows will try close-after-merge.

## Layering

### Layer Depth
First-order with defense-in-depth (same five layers as never-merge-prs). Meta-layered with the structural completion mechanism (task-move in pre-push hook): the framework provides a *correct* completion path (move task file to `completed/`) so the agent has somewhere productive to redirect the completion energy.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-merge-prs`
- `ai-sdlc--behavioral-guardrail--never-delete-branches`
- `ai-sdlc--failure-mode-countermeasure--task-move-as-completion-substitute` — the structural alternative the framework provides

### Guards Pattern
Guards the human-as-gatekeeper pattern at the issue lifecycle. Reinforces that the agent's job is to produce a reviewable artifact, not to close the loop on the human side.

### Based On Assumption
Agents will over-complete their tasks if not constrained. The human's role includes "what to close" as a separable decision from "what to merge." Both are reserved.

## Effectiveness

### Evidence of Effectiveness
- Five enforcement layers.
- Hermetic test coverage on the deny path.
- Paired with the productive alternative (task-move + finalSummary) so the agent has somewhere to redirect.

### Potential Weaknesses
- Same regex-bypass concerns as never-merge-prs.
- The rule prevents the agent from cleaning up stale issues that the human never gets around to — accumulating operator overhead.

### Comparable Approaches
Standard across mature agentic frameworks (Superpowers, GSD, BMAD all have similar rules). AI-SDLC's distinction is the multi-layer enforcement.

## Theory Linkage

Anchors **autonomy-theory** at the constant-oversight end for lifecycle-closure decisions. Reinforces the framework's distinction between *mechanical completion* (automated) and *decisional closure* (human-reserved).
