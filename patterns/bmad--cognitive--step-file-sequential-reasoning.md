# Pattern: Step-File Sequential Reasoning

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 36-56
- **Quote**:
> This uses **step-file architecture** for disciplined execution:
>
> - **Micro-file Design**: Each step is self-contained and followed exactly
> - **Just-In-Time Loading**: Only load the current step file
> - **Sequential Enforcement**: Complete steps in order, no skipping
> - **State Tracking**: Persist progress via spec frontmatter and in-memory variables
> - **Append-Only Building**: Build artifacts incrementally
>
> ### Step Processing Rules
>
> 1. **READ COMPLETELY**: Read the entire step file before acting
> 2. **FOLLOW SEQUENCE**: Execute sections in order
> 3. **WAIT FOR INPUT**: Halt at checkpoints and wait for human
> 4. **LOAD NEXT**: When directed, read fully and follow the next step file
>
> ### Critical Rules (NO EXCEPTIONS)
>
> - **NEVER** load multiple step files simultaneously
> - **ALWAYS** read entire step file before execution
> - **NEVER** skip steps or optimize the sequence
> - **ALWAYS** follow the exact instructions in the step file
> - **ALWAYS** halt at checkpoints and wait for human input

### Additional Occurrences

**PRD Create workflow** (src/bmm-skills/2-plan-workflows/bmad-create-prd/workflow.md, lines 18-43):
Identical "step-file architecture" block with the same core principles and critical rules, adding:
> - **NEVER** create mental todo lists from future steps

**Implementation Readiness workflow** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md, lines 9-36):
Same pattern with identical core principles and step processing rules.

**Create Epics workflow** (src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md, lines 12-37):
Same pattern verbatim.

**Code Review workflow** (src/bmm-skills/4-implementation/bmad-code-review/workflow.md, lines 12-35):
Same pattern verbatim.

**Brainstorming workflow** (src/core-skills/bmad-brainstorming/workflow.md, lines 19-28):
Described as "micro-file architecture" with the same principles.

The pattern appears in at least 7 major workflows, covering all 4 lifecycle phases.

## Pattern Description

BMAD decomposes complex workflows into a sequence of independent step files, each loaded just-in-time into the agent's context. The agent is forbidden from loading multiple step files simultaneously, previewing future steps, or deviating from the prescribed sequence. Each step file is self-contained: it includes its own rules, execution instructions, and transition directive to the next step.

This is a physical manifestation of sequential reasoning -- rather than listing steps in a single document and hoping the LLM follows them in order, each step is literally a separate file that the LLM must read and follow before it can even see the next step. The architecture forces single-step focus by making it impossible to read ahead.

## Underlying Theory

LLMs exhibit several failure modes when given a large multi-step plan in a single document:
1. **Step-skipping**: They optimize by collapsing multiple steps, especially if later steps seem more interesting.
2. **Premature optimization**: They restructure the sequence to what seems "more efficient."
3. **Attention drift**: In long documents, early steps lose salience as the model attends to later content.
4. **Mental todo lists**: They scan ahead and pre-commit to approaches before completing current work.

By physically separating steps into files, BMAD makes these failure modes structurally impossible. The LLM cannot skip to step 5 because it literally does not have step 5 in its context until step 4 tells it to load step 5. This is context-as-control-flow.

## Mechanism

### Structure
1. Each workflow begins with an initialization sequence that loads config
2. The initialization directs to step-01
3. Each step file contains: rules, instructions, and a NEXT directive
4. The NEXT directive names the next step file to load
5. Checkpoints within steps HALT execution for human approval
6. State is persisted in document frontmatter or in-memory variables

### Enforcement
- Physical file separation prevents reading ahead
- "NEVER load multiple step files simultaneously" explicitly prevents parallel loading
- "NEVER create mental todo lists from future steps" prevents cognitive pre-commitment
- "READ COMPLETELY" before acting prevents partial-step execution
- "ALWAYS halt at checkpoints" creates mandatory human gates within steps
- Frontmatter state tracking (`stepsCompleted` array) makes progress auditable

### Variations
- **Quick-dev** and **code-review**: Use `spec frontmatter and in-memory variables` for state tracking
- **PRD/epics/readiness**: Use `stepsCompleted` array in output file frontmatter
- **Brainstorming**: Describes it as "micro-file architecture" but same principles
- **Dev-story**: Uses a single-file `<workflow>` XML format with numbered steps instead of separate files, but enforces the same sequential rule: "Execute ALL steps in exact order; do NOT skip steps"

The dev-story variation is notable: it uses XML `<step>` tags within a single document rather than separate files. This trades physical separation for explicit markup, suggesting the framework considers numbered steps within XML adequate for the more constrained dev-story context.

## Cross-References

### Relies On Assumptions
- LLMs skip steps when given multi-step plans in a single document
- Physical file separation is stronger than verbal instructions for enforcing sequence
- Context window pressure encourages step-skipping optimization
- Agents cannot reliably self-regulate execution order

### Protected By Interceptions
- "NEVER skip steps or optimize the sequence" -- direct prohibition
- "NEVER create mental todo lists from future steps" -- prevents cognitive lookahead
- Checkpoint HALTs create mandatory pauses within steps

### Composes With Patterns
- Read-before-write (each step begins with "READ COMPLETELY")
- Checkpoint-gated progression (HALTs within steps)
- Append-only building (incremental artifact construction)
- Context hygiene via JIT loading (only current step in memory)

### Instances Across Frameworks
- **Superpowers**: decomposition-into-phases uses numbered checklists within a single file; BMAD elevates this to physical file separation
- **Get-Shit-Done**: plan-check-replan-loop uses task iteration but within a single plan document
- BMAD's step-file approach is the most aggressive enforcement of sequential reasoning observed across all three frameworks
