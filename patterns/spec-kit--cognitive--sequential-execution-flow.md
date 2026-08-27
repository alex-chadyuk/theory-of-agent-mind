# Pattern: Sequential Execution Flow with Error Exits

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 98-121
- **Quote**:
> 1. Parse user description from Input
>    If empty: ERROR "No feature description provided"
> 2. Extract key concepts from description
>    Identify: actors, actions, data, constraints
> 3. For unclear aspects:
>    - Make informed guesses based on context and industry standards
>    - Only mark with [NEEDS CLARIFICATION: specific question] if: [...]
> 4. Fill User Scenarios & Testing section
>    If no clear user flow: ERROR "Cannot determine user scenarios"
> 5. Generate Functional Requirements
> 6. Define Success Criteria
> 7. Identify Key Entities (if data involved)
> 8. Return: SUCCESS (spec ready for planning)

### Additional Occurrences
- **templates/commands/plan.md, lines 62-70**: 3-step sequential flow (Setup -> Load context -> Execute plan workflow)
- **templates/commands/tasks.md, lines 59-130**: Multi-step flow (Parse spec -> Parse plan -> Parse design docs -> Generate tasks)
- **templates/commands/clarify.md, lines 28-101**: 4-step flow (Load context -> Taxonomy scan -> Generate queue -> Sequential questioning loop)
- **templates/commands/implement.md, lines 51-172**: 10-step flow (Script -> Checklists -> Load context -> Setup -> Parse -> Execute -> Track -> Validate -> Hooks -> Report)
- **templates/commands/constitution.md, lines 17-84**: 8-step flow (Load -> Collect values -> Draft -> Consistency propagation -> Sync report -> Validation -> Write -> Summary)

## Pattern Description

Every Spec Kit command template encodes a numbered sequential execution flow that the agent must follow in order. Each step either produces an output that the next step consumes, or performs a validation that can terminate execution with an ERROR. The agent is not expected to reason about the ordering -- it is given as an explicit numbered list. This transforms complex multi-step reasoning into simple sequential instruction-following.

Key structural elements:
1. **Numbered steps**: Explicit ordering removes ambiguity about execution sequence
2. **Error exits**: Specific conditions produce ERROR messages and halt execution (e.g., empty input, missing scenarios, failed constitution check)
3. **Conditional branches**: Some steps have IF/ELSE logic (e.g., "If data involved" in specify, "If checklists incomplete" in implement)
4. **Output chaining**: Each step's output feeds the next step's input (spec -> plan -> tasks -> implementation)

## Underlying Theory

LLMs perform better when given explicit step-by-step instructions than when asked to reason about what to do next. This pattern eliminates the need for the agent to plan its own execution -- the template has already planned it. The numbered format also makes it easy to verify compliance: did the agent produce output for step 1 before step 2?

This is a direct structural intervention against a known LLM failure mode: skipping steps or reordering operations when given a complex task. By making the sequence explicit, the framework converts reasoning about WHAT to do into simple instruction-following about WHEN to do it.

## Mechanism

### Structure
```
For each command:
  1. Parse/Setup (always first -- get context)
  2-N. Core execution steps (ordered by dependency)
  N+1. Validation/output (always last)

Error exits at any step:
  If [condition]: ERROR "[message]"

Conditional steps:
  If [condition]: execute additional substeps
  Else: skip to next numbered step
```

### Enforcement
- Encoded as numbered lists in prompt text
- Error conditions provide explicit halt points
- The sequential numbering creates a natural compliance check: output should mirror the step ordering

### Variations
- **Simple flow** (3-4 steps): plan, tasks
- **Complex flow** (8-10 steps): specify, implement, constitution
- **Interactive flow**: clarify has a sequential questioning loop within its flow
- **Validation-heavy flow**: implement has checklist gate that can pause execution

## Cross-References

### Relies On Assumptions
- That LLMs follow numbered sequential instructions reliably
- That the template author has correctly ordered the steps by dependency

### Protected By Interceptions
- Error exits prevent the agent from producing output from malformed inputs
- Checklist gates (in implement) create hard stops within the sequence

### Composes With Patterns
- spec-kit--organizational--linear-pipeline-with-soft-gates (the pipeline's macro-level sequencing)
- spec-kit--behavioral--template-before-generation (templates encode the sequence)
- spec-kit--behavioral--prerequisite-script-execution (always the first step)

### Instances Across Frameworks
- **Superpowers**: Uses sequential skill execution but skills are invoked by the agent, not encoded as numbered lists
- **Get-Shit-Done**: Uses sequential phase execution but the planner agent determines the sequence, not the template

### Theory Linkage
- Implements the principle that structure is more reliable than judgment for enforcing execution order. Rather than trusting the agent to determine the right sequence, the template prescribes it.
