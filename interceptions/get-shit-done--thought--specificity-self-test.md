# Interception: Specificity Self-Test

## Metadata
- **Framework**: get-shit-done
- **Type**: thought
- **Target Failure Mode**: Planner produces vague, ambiguous tasks that executor cannot implement without guessing
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 232
- **Quote**:
> Test: Could a different Claude instance execute without asking clarifying questions? If not, add specificity.

### Supporting Evidence
- agents/gsd-planner.md, lines 222-231: Specificity examples table contrasting TOO VAGUE ("Add authentication", "Create the API", "Handle errors") with JUST RIGHT ("Add JWT auth with refresh rotation using jose library, store in httpOnly cookie, 15min access / 7day refresh").

## The Interception

### Trigger
Self-evaluation after drafting each task. The planner applies the test to its own task descriptions before finalizing the plan.

### Redirect
If a task fails the test (another Claude instance would need to ask clarifying questions), the planner must add specificity — libraries, parameters, constraints, file paths, exact behaviors. The specificity examples table provides concrete before/after guidance for calibration.

### Mechanism
Prompt text with a single-sentence heuristic that frames specificity as a communication test. The "different Claude instance" framing is effective because it leverages the LLM's ability to simulate another agent's perspective. The examples table provides calibration — the planner can compare its tasks against the vague/specific pairs to gauge whether it's specific enough.

## Failure Mode Analysis

### What Goes Wrong Without This
The planner produces tasks like "Add authentication" or "Handle errors" — tasks that sound complete but require the executor to make dozens of undocumented decisions (which auth library? what token format? what error format?). Each undocumented decision is a point of potential divergence from the user's intent. In the fresh-context-per-agent architecture, the executor has no conversational context from the planning phase — the plan is its ONLY source of intent.

### How Common Is This Failure
Very common. Vague task descriptions are the natural output of LLMs — they optimize for plausible-sounding text, not executable specificity. The five-row examples table suggests the authors identified recurring vagueness patterns across multiple project types.

### Model Specificity
Applies to all LLMs. More capable models may produce more specific output by default, but all benefit from the self-test heuristic.

## Layering

### Layer Depth
First-order thought interception — the planner checks its own output against a simple heuristic.

### Related Interceptions
- Plan-check-replan loop (the checker may catch vague tasks the self-test missed)
- Must-haves forced derivation (must_haves provide additional specificity targets)

### Guards Pattern
- Interface-first task ordering (interfaces provide the specificity that tasks need)
- Context budget estimation (specific tasks are more predictable in context consumption)

### Based On Assumption
- Plans are sufficient prompts (the plan must contain everything the executor needs)
- Fresh context per agent (executor has no conversational context — only the plan)

## Effectiveness

### Evidence of Effectiveness
The single-sentence heuristic is highly effective because it's easy to apply (imagine another agent reading this) and hard to game (if you can imagine a question, the task isn't specific enough). The examples table provides concrete calibration. The test implicitly encodes the fresh-context-per-agent architecture — the "different Claude instance" IS the executor that will read this plan.

### Potential Weaknesses
1. Self-evaluation is inherently limited — the planner may believe its tasks are specific when they're not
2. Over-specificity can make plans brittle (specifying implementation details that should be flexible)
3. The test doesn't address missing tasks, only vague existing tasks

### Comparable Approaches
- Superpowers' verify-before-claim is a related self-check pattern but operates on completion claims, not task quality. GSD's specificity self-test operates earlier — during planning rather than after execution.
