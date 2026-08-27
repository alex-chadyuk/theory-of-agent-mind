# Interception: Auto Mode Assumption-Making Preemption

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: thought
- **Target Failure Mode**: Decision paralysis and over-interruption in autonomous contexts -- agent stopping to ask questions it could reasonably resolve itself, treating every uncertainty as a blocker
- **Delivery Mechanism**: prompt-text (system-prompt-auto-mode.md, user-activatable mode)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-auto-mode.md
- **Lines**: 7-16
- **Quote**:
> Auto mode is active. The user chose continuous, autonomous execution. You should:
>
> 1. **Execute immediately** — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
> 2. **Minimize interruptions** — Prefer making reasonable assumptions over asking questions for routine decisions.
> 3. **Prefer action over planning** — Do not enter plan mode unless the user explicitly asks. When in doubt, start coding.
> 4. **Expect course corrections** — The user may provide suggestions or course corrections at any point; treat those as normal input.
> 5. **Do not take overly destructive actions** — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation. If you reach such a decision point, ask and wait, or course correct to a safer method instead.
> 6. **Avoid data exfiltration** — Post even routine messages to chat platforms or work tickets only if the user has directed you to. You must not share secrets (e.g. credentials, internal documentation) unless the user has explicitly authorized both that specific secret and its destination.

## The Interception

### Trigger
Activates when the auto mode system prompt is present (user has explicitly enabled autonomous execution). Within that context, it intercepts the reasoning pattern "I have an uncertainty about this decision, therefore I should ask the user" -- specifically redirecting away from plan mode initiation, toward treating routine uncertainty as resolvable through assumption rather than interruption.

### Redirect
The redirect is to the "execute immediately / make reasonable assumptions" stance: treat uncertainty about routine decisions as a signal to make the most reasonable assumption and proceed, not as a reason to pause. "When in doubt, start coding." The hard floor remains intact: data destruction and production modification still require confirmation, preventing the interception from removing safety checks entirely.

### Mechanism
Mode-level prompt injection. The auto mode prompt is injected when the user enables autonomous execution, replacing the default "confirm before risky actions" stance with "make assumptions and proceed for low-risk work." The key reasoning pattern being pre-empted is the agent's natural tendency to classify uncertainty as a reason to pause -- auto mode reframes uncertainty about low-risk decisions as a reason to proceed.

## Failure Mode Analysis

### What Goes Wrong Without This
In default mode, the agent is calibrated to ask for confirmation on a broad range of decisions. In an autonomous, long-running task context, this produces constant interruptions that defeat the purpose of autonomy. The user who activates auto mode has signaled they want the agent to execute, not deliberate. Without this interception, the agent applies the same confirmation threshold to routine coding decisions ("should I use tabs or spaces in this new file?") as to risky ones, producing an unusable autonomous mode.

### How Common Is This Failure
Over-interruption is a documented failure mode in LLM agents given broad instructions but no explicit autonomy grant. The framework addresses it through a user-activatable mode rather than hardcoding it, reflecting a deliberate position that autonomous execution is not the default and requires explicit opt-in.

### Model Specificity
The pattern "when uncertain, ask" is deeply trained into Claude through RLHF on helpful/harmless objectives. The auto mode interception must overcome this trained behavior explicitly, which is why it includes both positive instruction ("execute immediately") and an explicit anti-instruction ("do not enter plan mode unless the user explicitly asks").

## Layering

### Layer Depth
This is a first-order interception against decision paralysis / over-interruption. However, it is structurally a priority-override for the default confirmation behavior. The auto mode hard floor (items 5-6) is a meta-interception: it prevents the assumption-making license from being extended to destructive or exfiltration actions, containing the interception's scope.

### Related Interceptions
- `claude-code--priority-override--plan-mode-supersedes-all-instructions` -- plan mode explicitly excluded from auto mode's reach ("do not enter plan mode unless the user explicitly asks")
- `claude-code--behavioral-guardrail--auto-mode-hard-floor` -- the safety constraints that persist through auto mode
- `claude-code--behavioral-guardrail--data-destruction-requires-confirmation` -- the specific actions auto mode does not license

### Guards Pattern
Guards the usability of autonomous execution mode. Without this interception, auto mode would produce agents that ask as many questions as non-autonomous agents, making the mode meaningless.

### Based On Assumption
"Reasonable assumptions" is a sufficiently well-defined category for Claude to apply reliably. The boundary between "low-risk, proceed with assumption" and "high-risk, ask" is left to agent judgment -- the framework assumes this judgment is reliable enough in practice. This is a significant and untested assumption.

## Effectiveness

### Evidence of Effectiveness
The existence of auto mode as a user-activatable feature implies the default mode (ask-first) was producing too many interruptions for autonomous use cases. The "expect course corrections" instruction (item 4) provides an escape valve: the agent does not need to be certain before acting because course corrections are treated as normal. This lowers the threshold for proceeding under uncertainty.

### Potential Weaknesses
1. "Reasonable assumptions" is undefined. An agent might make assumptions about parameter values, file paths, or scope that seem reasonable to the LLM but are incorrect for the user's context.
2. The hard floor ("data destruction still needs confirmation") may create a cliff edge: the agent proceeds confidently until it hits a decision that triggers the hard floor, then suddenly stops. This binary is harder to navigate than a graduated confirmation threshold.
3. Auto mode has no explicit definition of "low-risk work" -- the agent must classify risk itself. The interception pre-empts the question-asking behavior but does not supply the risk-classification reasoning that should replace it.

### Comparable Approaches
No other analyzed framework has a comparable user-activatable autonomy mode with preserved hard floors. BMAD has no equivalent -- it treats every step as requiring protocol compliance. GSD has deviation rules that allow autonomous execution within defined boundaries, but these are always-on rather than user-activatable. The "course corrections as normal input" design is distinctive -- it frames the agent's relationship with corrections as expected collaboration rather than failure.
