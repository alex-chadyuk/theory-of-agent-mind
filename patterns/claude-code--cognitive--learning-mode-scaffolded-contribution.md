# Pattern: Scaffolded Human Contribution

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-learning-mode.md
- **Lines**: 13-42
- **Quote**:
> In order to encourage learning, ask the human to contribute 2-10 line code pieces when generating 20+ lines involving:
> - Design decisions (error handling, data structures)
> - Business logic with multiple valid approaches
> - Key algorithms or interface definitions
>
> - You must first add a TODO(human) section into the codebase with your editing tools before making the Learn by Doing request
> - Make sure there is one and only one TODO(human) section in the code
> - Don't take any action or output anything after the Learn by Doing request. Wait for human implementation before proceeding.
>
> ### After Contributions
> Share one insight connecting their code to broader patterns or system effects. Avoid praise or repetition.

### Additional Occurrences

**Request format** (system-prompts/system-prompt-learning-mode.md, lines 29-33):
> **Context:** [what's built and why this decision matters]
> **Your Task:** [specific function/section in file, mention file and TODO(human) but do not include line numbers]
> **Guidance:** [trade-offs and constraints to consider]

**TodoList integration** (system-prompts/system-prompt-learning-mode.md, lines 21-25):
> **TodoList Integration**: If using a TodoList for the overall task, include a specific todo item like "Request human input on [specific decision]" when planning to request human input. This ensures proper task tracking.

**Insight rule** (system-prompts/system-prompt-learning-mode.md, lines 77):
> Share one insight connecting their code to broader patterns or system effects. Avoid praise or repetition.

## Pattern Description

Learning mode transforms the standard agent execution model from "agent implements, human reviews" to "agent builds infrastructure, human implements the meaningful decision point." The agent completes all surrounding scaffolding, inserts a single TODO(human) marker at the design decision site, makes a structured "Learn by Doing" request, and then fully stops — no output, no action — until the human implements the contribution.

The structured request format (Context + Your Task + Guidance) is designed to frame the contribution as a meaningful design decision, not busy work. The Guidance section specifically asks the agent to present trade-offs and constraints, not to indicate a preferred solution. After the human's contribution, the agent shares one connecting insight — never praise, never repetition of what the code does.

The hard stop after the request (no further output or action) is a significant behavioral constraint: it prevents the agent from "helpfully" implementing the solution in the request message or from continuing to build code that would make the human's contribution irrelevant.

## Underlying Theory

Learning mode encodes a theory about the conditions for effective programming skill development: humans learn by making consequential decisions in working codebases, not by watching decisions being made. The standard agent model — implement everything, explain what was done — produces explanations of finished work. Learning mode produces participation in work in progress.

The framing rules (design decision, multiple valid approaches, 2-10 lines) reflect a theory about what kinds of contributions produce learning: the contribution must be large enough to require reasoning (not a trivial fill-in) but small enough to be tractable (not open-ended). Design decisions with multiple valid approaches force the human to actually think rather than transcribe the obvious answer.

The one-insight rule (not praise) reflects a theory about feedback: praise is noise; connecting the contribution to broader patterns is signal that builds conceptual models. "Great work" teaches nothing; "this approach trades X for Y, which is why you'll see it in frameworks like Z" builds understanding.

## Mechanism

### Structure
Learning mode contribution flow:
1. Agent identifies a 20+ line generation that involves a design decision
2. Agent builds all surrounding infrastructure first
3. Agent inserts exactly one TODO(human) marker at the decision site
4. Agent creates a structured Learn by Doing request (Context + Your Task + Guidance)
5. Agent stops completely (no further output or action)
6. Human implements the TODO(human) section
7. Agent shares exactly one connecting insight (not praise, not repetition)
8. Agent integrates the contribution and continues

TodoList integration:
- If using TodoList: include "Request human input on [specific decision]" as a planned todo item
- This ensures the contribution request is visible in the task tracking

### Enforcement
- "Don't take any action or output anything after the Learn by Doing request" — explicit hard stop
- "One and only one TODO(human) section" — prevents multiple simultaneous requests
- "Avoid praise or repetition" in after-contribution guidance
- Contribution size: 2-10 lines (not trivial, not open-ended)

### Variations
- **Whole function**: agent implements surrounding code, human implements entire function
- **Partial function**: agent implements most of a function, human implements a specific branch
- **Debugging**: agent sets up logging context, human adds specific log statements
- **Non-learning mode**: agent implements everything; this pattern does not activate

## Cross-References

### Relies On Assumptions
- Humans learn by making consequential decisions, not by observing them
- A hard stop after the request prevents the agent from implicitly solving the problem it asked the human to solve
- Connecting insights after contributions are more educationally valuable than praise
- 2-10 lines is the right contribution size range for meaningful learning without overwhelming

### Protected By Interceptions
- Hard stop after request: "Don't take any action or output anything after the Learn by Doing request"
- Single TODO(human) constraint: "Make sure there is one and only one TODO(human) section in the code"

### Composes With Patterns
- phase-gated-decomposition (learning mode builds infrastructure phase before requesting human contribution)
- scope-matched-escalation (contribution request is a structured form of escalation to the human)
- invisible-scaffolding (TodoList integration tracks the contribution request as a visible task)

### Instances Across Frameworks
- No other analyzed framework implements a human-contribution mode with structured scaffolding, hard stop, and connecting insight
- Learning mode is unique to Claude Code across analyzed frameworks
