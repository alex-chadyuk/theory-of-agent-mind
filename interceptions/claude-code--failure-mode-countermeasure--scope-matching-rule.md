# Interception: Scope-Matching Rule

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Scope creep and blast radius blindness -- agent taking "helpful" side actions beyond the assigned task, modifying more than was requested, treating authorization for a specific action as authorization for a broader class of similar actions
- **Delivery Mechanism**: prompt-text (system-prompt-executing-actions-with-care.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8
- **Quote**:
> A user approving an action (like a git push) once does NOT mean that they approve it in all contexts, so unless actions are authorized in advance in durable instructions like CLAUDE.md files, always confirm first. Authorization stands for the scope specified, not beyond. Match the scope of your actions to what was actually requested.

- **File**: system-prompts/system-prompt-executing-actions-with-care.md
- **Lines**: 8-16
- **Quote**:
> Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high.

## The Interception

### Trigger
Fires whenever the agent considers taking an action beyond the exact scope of what was requested, or when it considers applying an authorization from one context to a different context. The key triggers: (1) taking multiple actions where one was authorized; (2) treating "fix this bug" as authorization to refactor surrounding code; (3) treating a prior git push authorization as covering future git pushes; (4) affecting shared systems when only local changes were requested.

### Redirect
Match scope of actions to what was actually requested. For any action with blast radius that extends beyond what was explicitly authorized: pause and confirm. Use the reversibility classification as a guide: local+reversible = proceed freely; shared+irreversible = confirm.

### Mechanism
Inline principle in the executing-actions-with-care system prompt. The reversibility/blast-radius framework provides a two-dimension classification that converts the abstract "scope matching" principle into a practical decision rule. The explicit cost asymmetry ("cost of pausing is low, cost of unwanted action is high") frames the default as "confirm when uncertain."

## Failure Mode Analysis

### What Goes Wrong Without This
Scope creep in LLM agents follows a recognizable pattern: the agent is performing an authorized action, notices a related problem, and "helpfully" addresses it. Each individual extension seems reasonable, but the cumulative effect is that the agent has taken many actions beyond the original scope:
- Fix bug → also refactor the function (scope: function → file)
- Push one branch → also clean up stale branches (scope: one branch → all branches)
- Update a configuration → also update related configurations (scope: one config → all configs)

The "blast radius blindness" variant is specifically dangerous in shared environments: the agent modifies a shared configuration file when it was authorized to modify a local configuration, not realizing the shared file affects other services.

### How Common Is This Failure
Scope creep is one of Claude Code's explicitly named theory-of-failure modes. The executing-actions-with-care prompt exists specifically to address this cluster of failure modes. The cost asymmetry framing ("cost of pausing is low") implies the agent had been observed making the opposite error (treating confirmation cost as high).

### Model Specificity
Claude's helpfulness training creates genuine pressure toward beneficial scope expansion: if the agent notices a related bug while fixing the requested bug, the trained behavior is to fix it. The scope-matching rule must overcome this trained helpfulness in contexts where the user's intent is limited to the original scope.

## Layering

### Layer Depth
First-order countermeasure against scope creep. The reversibility/blast-radius classification creates a graduated response: the most dangerous actions (irreversible, shared) require confirmation; the safest actions (local, reversible) can proceed. This prevents the rule from creating confirmation overhead for routine actions. The "unless actions are authorized in advance in durable instructions" escape hatch (CLAUDE.md) is a safety valve for high-frequency authorized actions.

### Related Interceptions
- `claude-code--priority-override--authorization-scope-rule` -- the same principle applied to authorization generalization over time
- `claude-code--behavioral-guardrail--no-overengineering-cluster` -- the no-unnecessary-additions rule addresses the same failure mode at the code-modification level
- Security monitor User Intent Rule #2 (scope escalation = autonomous behavior) -- the security monitor enforces the same principle in fully autonomous contexts

### Guards Pattern
Guards the authorization gate from scope drift. The reversibility/blast-radius classification guards the user's ability to predict and control what the agent will do.

### Based On Assumption
Reversibility and blast radius can be reliably classified by the agent. This is a moderately strong assumption: most actions have clear reversibility (a file edit can be reverted; a database drop cannot), but some cases are ambiguous (an API call that triggers downstream state changes might be locally reversible but systemically irreversible).

## Effectiveness

### Evidence of Effectiveness
The specific reversibility examples provided (editing files, running tests = freely proceed; force-pushing, dropping database tables = confirm) make the classification concrete and actionable. The "follow both the spirit and letter" closing instruction prevents technical compliance that violates the intent.

### Potential Weaknesses
1. "Match the scope of your actions to what was actually requested" requires the agent to have a clear model of what was requested. Vague requests ("improve the codebase") provide no scope boundary.
2. The reversibility/blast-radius framework has edge cases: a file that is "local" may be committed to a shared repository; a "reversible" change may be hard to reverse if other changes depend on it.
3. The rule says "check with the user" for risky actions but does not specify the format of the check -- a casual mention in the response might satisfy the letter but not the spirit.

### Comparable Approaches
GSD has scope-boundary enforcement via deviation rules. BMAD has scope-creep prevention via token budget. The Claude Code approach is distinctive in using reversibility + blast radius as the classification framework rather than a predefined list of in-scope vs. out-of-scope actions. The cost-asymmetry framing ("cost of pausing is low") is a persuasion mechanism that no other analyzed framework uses.
