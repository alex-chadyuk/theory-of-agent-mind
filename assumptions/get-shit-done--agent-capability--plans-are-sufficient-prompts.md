# Assumption: A Plan File Is a Complete Prompt for Execution

## Metadata
- **Framework**: get-shit-done
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 93-99
- **Quote**:
> ## Plans Are Prompts
>
> PLAN.md IS the prompt (not a document that becomes one). Contains:
> - Objective (what and why)
> - Context (@file references)
> - Tasks (with verification criteria)
> - Success criteria (measurable)

### Supporting Evidence
- **File**: agents/gsd-planner.md, lines 224-232 — Specificity test: "Could a different Claude instance execute without asking clarifying questions? If not, add specificity."
- **File**: agents/gsd-planner.md, lines 155-178 — Task anatomy requiring exact file paths, specific action instructions, automated verify commands, and measurable done criteria
- **File**: agents/gsd-executor.md, lines 64-69 — Executor parses plan frontmatter, objective, context references, and tasks

## The Assumption

GSD assumes that a well-structured PLAN.md file contains everything a fresh executor agent needs to implement a feature correctly without additional context gathering, clarification, or interpretation. The plan must be so specific that "a different Claude instance" could execute it without questions. This assumes that all relevant context can be pre-captured in a plan document, that the level of specificity achievable by the planner is sufficient for unambiguous execution, and that the executor can reconstruct enough understanding from file references alone.

## Why This Is an Assumption

Plans inevitably lose context that existed in the planner's conversation history: nuanced understanding of trade-offs considered and rejected, implicit constraints the user communicated through their responses, the "feel" of what the user wants. A plan saying "use jose library (not jsonwebtoken -- CommonJS issues with Edge runtime)" captures one decision, but the planner may have understood dozens of similar constraints that didn't make it into the document. A framework making the opposite assumption might keep the same agent running throughout planning and execution, preserving conversational context.

## Implications

This drives the planner's extreme specificity requirements: exact file paths, precise library choices with justifications, concrete verification commands, measurable acceptance criteria. It forces the planner to externalize all implicit knowledge into the document. When plans are insufficiently specific, the executor must make its own decisions (potentially diverging from user intent) or waste context on discovery. The plan-checker agent exists partly to catch specificity gaps before they reach execution.

## Dependencies and Conflicts

### Depends On
- Planner agent has sufficient capability to externalize all relevant context
- @file references in plans correctly point to necessary context files
- The level of detail that fits in a plan is sufficient for unambiguous implementation

### Conflicts With
- Continuous-session approaches where context accumulates naturally
- Approaches that allow executor agents to ask clarifying questions
- Pair-programming models where the user provides context interactively

### Related Patterns
- Task anatomy (files, action, verify, done) as completeness checklist
- Interface-first task ordering to prevent "scavenger hunt" anti-pattern
- Context references (@file) for supplementary information

### Related Interceptions
- Plan checker validates task completeness (all required fields present)
- Specificity test as a mental model for planners
