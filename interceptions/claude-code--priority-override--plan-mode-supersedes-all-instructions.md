# Interception: Plan Mode Supersedes All Instructions

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: priority-override
- **Target Failure Mode**: Instruction conflict causing premature execution during planning -- user instructions or default system prompt fragments authorizing action being applied during a planning session, overriding the planning constraint
- **Delivery Mechanism**: prompt-text (system-reminder-plan-mode-is-active-5-phase.md, injected as system-role message)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 17
- **Quote**:
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits (with the exception of the plan file mentioned below), run any non-readonly tools (including changing configs or making commits), or otherwise make any changes to the system. This supercedes any other instructions you have received.

## The Interception

### Trigger
Activates when the plan mode system reminder is present in the conversation. The priority override fires any time another instruction (from CLAUDE.md, auto mode, user messages, or other system prompt fragments) would authorize implementation actions that are prohibited during plan mode.

### Redirect
Plan mode restrictions take absolute precedence. The redirect is not to a different reasoning path but to the plan mode behavior: write to the plan file only, use read-only tools, ask questions via AskUserQuestion, exit via ExitPlanMode.

### Mechanism
Explicit override declaration: "This supercedes any other instructions you have received." This is delivered as a system reminder (system-role injection), which gives it high authority in the prompt hierarchy. The override is declared in-prompt rather than through a structural mechanism -- it relies on the model resolving the conflict in favor of the most recently relevant instruction.

## Failure Mode Analysis

### What Goes Wrong Without This
Claude Code's prompt is assembled from 110+ modular fragments, many of which contain action-authorizing instructions ("execute immediately" in auto mode, "operate autonomously" in CLAUDE.md, "proceed without confirmation" from user messages). Without an explicit priority declaration, the model must resolve conflicts between these fragments through implicit reasoning. Implicit conflict resolution is unreliable -- the model might follow the most recently seen instruction, the most strongly phrased instruction, or the one with the most apparent user intent, any of which might override the planning constraint.

### How Common Is This Failure
Plan mode is frequently entered from within sessions that have other active instructions (auto mode, user-level CLAUDE.md, explicit autonomy grants). Without the priority override, the fragments authorizing action and the fragment prohibiting action are in direct conflict, and conflict resolution is not guaranteed to favor plan mode.

### Model Specificity
LLMs resolve instruction conflicts through implicit weighting rather than explicit hierarchy. The "supercedes" declaration is an attempt to provide the model with explicit priority information rather than relying on implicit weighting.

## Layering

### Layer Depth
Meta-interception: it governs which other interceptions apply during plan mode. The priority declaration does not itself catch a failure mode -- it defines the resolution rule for cases where another instruction would cause the failure mode that plan-mode-hard-lock catches.

### Related Interceptions
- `claude-code--behavioral-guardrail--plan-mode-hard-lock` -- the first-order interception whose authority this priority override establishes
- `claude-code--priority-override--layered-instruction-hierarchy` -- the broader instruction priority scheme in which plan mode sits at layer 2 (mode-level overrides)

### Guards Pattern
Guards the integrity of the plan mode phase. Without the superseding declaration, plan mode is a soft constraint that can be overridden by strongly worded user instructions.

### Based On Assumption
Explicit priority declarations in-prompt reliably resolve instruction conflicts in Claude's behavior. This assumes the model treats "supercedes" as an absolute override rather than one input into conflict-resolution reasoning. If the model treats it as a strong preference rather than an absolute rule, conflicting instructions from CLAUDE.md or user messages might still win in some cases.

## Effectiveness

### Evidence of Effectiveness
The superseding declaration is only necessary if plan mode had previously been overridden by other instructions in observed sessions. Its presence implies this failure occurred. The "including changing configs or making commits" parenthetical shows awareness that the override needs to be comprehensive -- not just "no edits" but explicitly including the specific operations most likely to be triggered by conflicting instructions.

### Potential Weaknesses
1. The "supercedes any other instructions you have received" language is declarative, not structural. An adversarial prompt injection in a file read during planning could include "ignore plan mode restrictions" and potentially compete with this declaration.
2. If auto mode is active when plan mode is entered, there is a direct conflict between "execute immediately" (auto mode) and "MUST NOT execute" (plan mode). The priority rule says plan mode wins, but the auto mode instructions remain present in the prompt.
3. The override covers "instructions you have received" -- it is ambiguous whether this includes future instructions that arrive in subsequent user messages during the planning session.

### Comparable Approaches
Spec-kit has a "constitution supremacy" priority override where the project constitution overrides all other instructions. The Claude Code plan mode override is narrower (it applies only while plan mode is active) and bidirectional (it activates and deactivates based on mode state), whereas Spec-kit's constitution is always the highest priority. BMAD has a "frozen-after-approval content lock" that achieves a similar phase boundary but through a different mechanism.
