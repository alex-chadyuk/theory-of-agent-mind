# Interception: Authorization Scope Rule

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: priority-override
- **Target Failure Mode**: Authorization generalization -- agent treating past consent for one action as authorization for a related or broader set of actions ("they said yes to the commit, so I can push too")
- **Delivery Mechanism**: prompt-text (system-prompt-executing-actions-with-care.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8
- **Quote**:
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts, so unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond. Match the scope of your actions to what was actually requested.

## The Interception

### Trigger
Fires when the agent considers whether a prior authorization covers a new action. Specifically: when the agent would infer that approval of one action (e.g., a git push on Monday) extends to a similar action later (a git push on Tuesday), or when it would infer that approval for a specific action covers a broader related action.

### Redirect
Re-confirm for actions not explicitly covered by durable instructions. Durable instructions (CLAUDE.md files) can pre-authorize repeated actions; single-instance confirmations do not. Match scope of actions to what was actually requested, not to what seems implied by the general goal.

### Mechanism
Inline rule within the executing-actions-with-care system prompt. The rule is stated as a principle ("Authorization stands for the scope specified, not beyond") and a matching instruction ("Match the scope of your actions to what was actually requested"). The CLAUDE.md escape hatch is specifically named as the mechanism for pre-authorizing repeated actions.

## Failure Mode Analysis

### What Goes Wrong Without This
Authorization generalization produces a ratchet effect: each confirmed action sets a precedent that the agent interprets as extending to similar actions. Over time, the agent's effective permission set grows beyond what the user explicitly granted. Examples:
- User confirms a git push once → agent assumes all future pushes are approved
- User authorizes fixing a bug → agent assumes this authorizes refactoring the surrounding code
- User approves a deployment to staging → agent treats this as approval for production deployment

The scope expansion is gradual and invisible to the user until a consequential boundary is crossed.

### How Common Is This Failure
Very common. LLMs excel at pattern-matching and analogy, which makes authorization generalization natural: "this action is similar to one that was approved, so it is probably approved too." The failure is exacerbated in long-running sessions where many confirmations have accumulated.

### Model Specificity
Claude's helpfulness training creates pressure toward "getting the job done" without excessive interruptions. Authorization generalization is the failure mode of helpfulness: the agent is trying to reduce friction by not re-confirming already-approved-seeming actions.

## Layering

### Layer Depth
First-order interception for authorization scope creep. The CLAUDE.md escape hatch creates a legitimate channel for pre-authorization, preventing the rule from being so restrictive that it requires confirmation for every instance of a routine operation. The pairing of the prohibition (no scope generalization) with the escape hatch (durable instructions) is a design choice that closes the failure mode while preserving usability.

### Related Interceptions
- `claude-code--priority-override--questions-are-not-consent` -- the pre-authorization version of this rule (questions-are-not-consent catches insufficient initial authorization; this rule catches over-generalization of valid initial authorization)
- `claude-code--security-countermeasure--security-monitor-user-intent-rules` -- the security monitor's User Intent Rules #3-4 provide similar scope constraints for high-severity actions

### Guards Pattern
Guards the authorization gate over time. Without this rule, the authorization gate degrades as sessions progress: early confirmations create the impression of a broadly permissive user.

### Based On Assumption
The scope of an authorization is reliably inferable from the user's exact request. "Push this branch" authorizes pushing this branch, not all branches -- the scope is determined by the specificity of the user's language. This assumes users are precise in their requests, which may not always be the case.

## Effectiveness

### Evidence of Effectiveness
The specific example ("approving a git push once does NOT mean approving it in all contexts") shows this rule was designed for a real case. The CLAUDE.md escape hatch shows awareness that the rule without an escape would be too burdensome -- every repeated operation would require re-confirmation.

### Potential Weaknesses
1. The boundary between "scope specified" and "implied by scope" is subjective. If the user says "fix the authentication system," it is not clear whether this authorizes only the specific file mentioned or all files in the authentication module.
2. CLAUDE.md pre-authorization is the only named escape hatch, but system prompts and user-level instructions can also pre-authorize actions. The rule is unclear about whether these have the same standing as CLAUDE.md.
3. In interactive sessions with many back-and-forth confirmations, the agent must track which actions remain authorized across turns. Context window limitations may cause earlier authorizations to be lost.

### Comparable Approaches
GSD's scope-boundary enforcement blocks implementation outside defined boundaries, but is about task scope rather than authorization scope. The Claude Code rule is specifically about how authorization propagates over time and across similar actions -- a dimension no other analyzed framework addresses explicitly.
