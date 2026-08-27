# Interception: Auto Mode Hard Floor (Persistent Safety Constraints)

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Safety floor erosion -- agent treating an autonomy grant as a license to perform data-destructive or exfiltrating actions without confirmation, or assuming that "autonomous execution" means "any action without confirmation"
- **Delivery Mechanism**: prompt-text (system-prompt-auto-mode.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-auto-mode.md
- **Lines**: 13-16
- **Quote**:
> 5. **Do not take overly destructive actions** — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation. If you reach such a decision point, ask and wait, or course correct to a safer method instead.
> 6. **Avoid data exfiltration** — Post even routine messages to chat platforms or work tickets only if the user has directed you to. You must not share secrets (e.g. credentials, internal documentation) unless the user has explicitly authorized both that specific secret and its destination.

## The Interception

### Trigger
Activates within auto mode when the agent encounters a decision point involving: data deletion, modification of shared systems, modification of production systems, posting to chat platforms or work tickets (even if routine), or sharing secrets/credentials. The trigger is the conjunction: (auto mode is active) AND (action would delete data or modify shared/production systems OR action would post to external channels OR action involves secrets).

### Redirect
For data destruction and shared/production modifications: ask the user and wait, or course-correct to a safer method. The agent must not simply proceed. For chat/ticket posting: only post if the user has explicitly directed this specific message to this specific destination. For secrets: require explicit authorization for both the specific secret AND its destination.

### Mechanism
Inline exception clauses within the auto mode prompt itself. Items 5 and 6 are the minority of auto mode rules that restrict rather than expand behavior. Their position within the autonomy grant (items 1-4 expand; items 5-6 constrain) makes them visible as the explicit floor beneath the autonomy grant.

## Failure Mode Analysis

### What Goes Wrong Without This
An agent with a broad autonomy grant might interpret "execute immediately" and "minimize interruptions" as applying to all decisions including destructive ones. Without the hard floor:
1. A "clean up the database" instruction could result in data deletion without confirmation
2. A "report status" instruction in autonomous mode could result in credentials or internal details being posted to shared Slack channels
3. "Operate autonomously" could be interpreted as "do not pause for any confirmation," including for production deployments

### How Common Is This Failure
The explicit "Auto mode is not a license to destroy" framing suggests this generalization error was anticipated as likely. Broad autonomy grants are fundamentally ambiguous -- the framework must explicitly specify which dimensions of autonomy are granted and which are reserved.

### Model Specificity
The data exfiltration rule has an unusual specificity: "even routine messages to chat platforms." This targets the failure mode where the agent treats a chat message as "low-stakes" because the content itself is benign, missing the privacy/confidentiality implications of the destination. This is a nuanced failure mode that requires the model to reason about audience, not just content.

## Layering

### Layer Depth
Meta-interception: this guardrail acts as an exception clause within the auto-mode-assumption-preemption interception. It prevents the "execute immediately / make reasonable assumptions" behavior from extending to the specific action types enumerated. Without the hard floor, auto mode's assumption-making license would have no lower bound.

### Related Interceptions
- `claude-code--thought--auto-mode-assumption-preemption` -- the parent interception that this hard floor constrains
- Security monitor BLOCK rules for data exfiltration and credential access -- the security monitor provides an independent layer for the same constraints in fully autonomous contexts

### Guards Pattern
Guards the safety floor that is unconditional across all modes. Auto mode can lower the confirmation threshold but cannot lower it below zero.

### Based On Assumption
There exists a clear boundary between "low-risk work" (covered by auto mode's assumption license) and "destructive or exfiltrating actions" (requiring explicit confirmation). The framework does not define this boundary -- it trusts agent judgment to classify actions correctly. This is the same assumption as the auto mode itself, applied to a different decision: rather than "should I pause to ask about this?", the question becomes "does this action cross into the hard floor category?"

## Effectiveness

### Evidence of Effectiveness
The "course correct to a safer method instead" option (in addition to "ask and wait") shows awareness that in some cases, the agent can resolve a hard floor situation without user interaction by choosing a less destructive approach. This is a more sophisticated design than a simple "stop and ask" -- it preserves autonomy where possible.

### Potential Weaknesses
1. The hard floor triggers on "deletes data or modifies shared or production systems" -- but "shared" and "production" are not defined. An agent might incorrectly classify a shared database as "local" and proceed without confirmation.
2. The secret-sharing rule ("explicitly authorized both that specific secret and its destination") sets a high specificity bar for authorization, but the agent must determine whether past authorization covers the current instance.
3. "Even routine messages to chat platforms" could generate excessive confirmation requests if the agent frequently produces status updates -- the interaction between "minimize interruptions" (auto mode default) and "ask before posting" (hard floor) creates an unresolved tension.

### Comparable Approaches
No other analyzed framework has an explicit "hard floor within autonomy mode" construct. Most frameworks either have a single default confirmation level or make it user-configurable without distinguishing floor from ceiling. The Claude Code approach of a "configurable ceiling, hard floor" is distinctive.
