# Assumption: Users Provide Goals ("What"), Not Methods ("How")

## Metadata
- **Framework**: superpowers
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 113-115
- **Quote**:
> ## User Instructions
>
> Instructions say WHAT, not HOW. "Add X" or "Fix Y" doesn't mean skip workflows.

### Supporting Evidence
- **File**: skills/brainstorming/SKILL.md, lines 75-78 — Framework expects to elicit requirements through questions: "For appropriately-scoped projects, ask questions one at a time to refine the idea. Prefer multiple choice questions when possible, but open-ended is fine too. Only one question per message."
- **File**: skills/brainstorming/SKILL.md, lines 88-89 — Agent determines the approach: "Propose 2-3 different approaches with trade-offs. Present options conversationally with your recommendation and reasoning."
- **File**: skills/writing-plans/SKILL.md, lines 9-12 — Plan assumes the engineer has zero context: "Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it."
- **File**: skills/subagent-driven-development/implementer-prompt.md, lines 19-27 — Subagents ask about ambiguity rather than following literal instructions: "If you have questions about: The requirements or acceptance criteria, The approach or implementation strategy, Dependencies or assumptions, Anything unclear in the task description — **Ask them now.** Raise any concerns before starting work."

## The Assumption

The framework assumes that user inputs are high-level goals ("Add authentication", "Fix the login bug") rather than detailed implementation instructions. When the user says "Add X," the framework interprets this as a trigger for the full brainstorming pipeline — exploring context, asking clarifying questions, proposing approaches — rather than as a direct instruction to write specific code. The "what not how" framing explicitly prevents the agent from treating user instructions as process directives: "Add X" does not mean "skip the design phase and just add X."

## Why This Is an Assumption

Many technical users do provide "how" instructions: "Use a middleware pattern for auth", "Add a Redis cache layer", "Refactor this to use the Strategy pattern." These users have already made design decisions and want the agent to implement them directly. The framework's insistence on brainstorming even when the user has specified an approach creates friction: the user says "Add a Redis cache" and the framework responds with clarifying questions about whether Redis is the right choice. A framework making the opposite assumption would treat specific technical instructions as implementation directives and only trigger design exploration for genuinely ambiguous requests.

## Implications

The "what not how" assumption means user instructions are always interpreted through the lens of the brainstorming process. Even explicit technical requests are routed through the clarifying-questions → propose-approaches → present-design pipeline. This can be valuable when the user hasn't thought through implications, but frustrating when they have. The user override mechanism (CLAUDE.md instructions override skills) provides an escape, but requires the user to proactively configure overrides rather than the framework adapting to the instruction's specificity. The writing-plans skill further reinforces this by assuming "the engineer has zero context" — treating every implementer (human or agent) as needing comprehensive hand-holding.

## Dependencies and Conflicts

### Depends On
- User is willing to answer clarifying questions even for seemingly clear requests
- The brainstorming process adds value even when the user has a specific approach in mind
- The user override mechanism (CLAUDE.md) is sufficient for users who want direct implementation

### Conflicts With
- Expert users who provide detailed technical specifications
- "Just do it" workflows where the user wants immediate implementation
- Pair-programming models where the user provides real-time "how" guidance

### Related Patterns
- Decomposition (breaking user goals into structured design)
- Perspective-taking (proposing multiple approaches to a user-stated goal)
- Escalation (asking clarifying questions before acting)

### Related Interceptions
- "Instructions say WHAT, not HOW. 'Add X' or 'Fix Y' doesn't mean skip workflows." — reframes all user input as goal-level
- HARD-GATE on brainstorming — structurally prevents direct implementation
