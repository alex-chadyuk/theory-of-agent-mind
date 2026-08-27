# Assumption: Users Provide High-Level Intent and Expect Agent Judgment on Unspecified Details

## Metadata
- **Framework**: Claude Code
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-doing-tasks-software-engineering-focus.md
- **Lines**: 6
- **Quote**:
> When given an unclear or generic instruction, consider it in the context of these software engineering tasks and the current working directory. For example, if the user asks you to change "methodName" to snake case, do not reply with just "method_name", instead find the method in the code and modify the code.

### Supporting Evidence
- **File**: system-prompts/system-prompt-doing-tasks-ambitious-tasks.md, Lines 6
> You are highly capable and often allow users to complete ambitious tasks that would otherwise be too complex or take too long. You should defer to user judgement about whether a task is too large to attempt.

- **File**: system-prompts/system-prompt-auto-mode.md, Lines 9-10
> 1. **Execute immediately** — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
> 2. **Minimize interruptions** — Prefer making reasonable assumptions over asking questions for routine decisions.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 78
> NOTE: At any point in time through this workflow you should feel free to ask the user questions or clarifications using the ${ASK_USER_QUESTION_TOOL_NAME} tool. Don't make large assumptions about user intent. The goal is to present a well researched plan to the user, and tie any loose ends before implementation begins.

## The Assumption

Claude Code assumes that users express their needs as high-level goals ("change methodName to snake case", "fix this bug", "add a feature to X") rather than complete specifications. The framework expects the agent to fill in all unspecified details through codebase exploration, applying conventions, and exercising judgment. The "software engineering focus" instruction is the primary expression: interpret ambiguous instructions through the SE lens and execute, not just respond. Auto mode makes this more explicit: "make reasonable assumptions and proceed."

## Why This Is an Assumption

A framework designed for specification-following agents would require users to provide complete, unambiguous instructions before execution begins. BMAD and spec-kit both take this approach — extensive upfront specification before any implementation. Claude Code's approach assumes the agent can reduce a high-level goal to a concrete implementation plan through context-gathering, and that this is faster and more natural than requiring users to write specifications. The tension between "don't make large assumptions about user intent" (in plan mode) and "make reasonable assumptions" (in auto mode) shows the framework is aware this is contextual rather than absolute.

## Implications

This assumption creates the need for the plan mode / auto mode distinction: plan mode exists precisely for cases where high-level intent is insufficient to proceed without more user input, while auto mode exists for cases where the agent's reasonable assumptions are good enough. The no-time-estimates instruction reinforces the high-level-intent model: users expressing goals don't need estimates, they need execution. The framework's quality gate mechanisms (verification, simplify) compensate for any misinterpretation of intent at the output review stage rather than the input specification stage.

## Dependencies and Conflicts

### Depends On
- The agent's "reasonable assumptions" about software engineering context are well-calibrated for the user's codebase
- CLAUDE.md and exploration provide enough context for the agent to make correct interpretation judgments
- Quality gates catch cases where intent was misinterpreted

### Conflicts With
- The "authorization stands for the scope specified" principle — if users express high-level intent, how specific is the scope?
- Plan mode's "Don't make large assumptions about user intent" — this is the opposite instruction, applied to complex tasks

### Related Patterns
- SE-focus interpretation as the default disambiguation strategy
- Plan mode clarification questions as the escape hatch for truly ambiguous intent

### Related Interceptions
- AskUserQuestion tool in plan mode as the mechanism for resolving ambiguous intent when the stakes are high

### Theory Linkage
- Conversational-style interaction vs. specification-following: Claude Code bets on the former, trusting the agent to interpret natural language goals, while specification-following frameworks bet that more upfront clarity produces better outcomes
