# Assumption: Instruction Fidelity Requires Extreme Emphasis and Repetition

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 6-13
- **Quote**:
> - Execute ALL steps in exact order; do NOT skip steps
> - Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries". Continue in a single execution until the story is COMPLETE
> - Do NOT schedule a "next session" or request review pauses unless a HALT condition applies.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 42-51 (repeated verbatim as `<critical>` elements)
> <critical>Execute ALL steps in exact order; do NOT skip steps</critical>
> <critical>Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries"...</critical>
> <critical>Do NOT schedule a "next session" or request review pauses unless a HALT condition applies.</critical>

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 288-291
> <critical>NEVER implement anything not mapped to a specific task/subtask in the story file</critical>
> <critical>NEVER proceed to next task until current task/subtask is complete AND tests pass</critical>
> <critical>Execute continuously without pausing until all tasks/subtasks are complete or explicit HALT condition</critical>

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md, Lines 28-37
> - **NEVER** load multiple step files simultaneously
> - **ALWAYS** read entire step file before execution
> - **NEVER** skip steps or optimize the sequence
> - **ALWAYS** update frontmatter
> - **ALWAYS** follow the exact instructions
> - **ALWAYS** halt at menus and wait for user input
> - **NEVER** create mental todo lists from future steps

- **File**: src/bmm-skills/4-implementation/bmad-code-review/workflow.md, Lines 29-35
> Identical NEVER/ALWAYS rules repeated.

## The Assumption

BMAD assumes that LLMs have a strong tendency to deviate from instructions unless those instructions are stated with extreme emphasis (ALL CAPS, NEVER/ALWAYS/MUST/CRITICAL markers, bold text, repetition). The framework uses a multi-layered emphasis strategy: rules are stated in the header prose, then repeated verbatim inside `<critical>` XML tags, then reinforced again in workflow steps. The sheer density of emphatic language -- NEVER appearing dozens of times across workflow files -- reveals a deep belief that normal-strength instructions will be violated.

## Why This Is an Assumption

This is a belief about LLM compliance psychology, not an established fact. The opposite assumption would be that LLMs follow instructions reliably when stated clearly once, without emphasis markers or repetition. Some frameworks use concise, non-emphatic instruction sets and achieve good results. The question is whether NEVER/ALWAYS/MUST emphasis actually increases compliance, or whether it adds noise that may even reduce comprehension. BMAD's position is that emphasis is necessary and that repetition is not redundant but a critical reliability mechanism.

## Implications

BMAD's workflow files are substantially longer than they would be without emphasis repetition. The dev-story workflow states its critical rules in the header section AND again as `<critical>` elements at the start of the workflow XML -- exact duplicates. This increases token consumption and context usage. The framework has essentially developed a "shouting" convention where the volume of emphasis correlates with the importance of the instruction. This pattern is consistent enough to constitute a formal BMAD convention.

## Dependencies and Conflicts

### Depends On
- LLMs respond to emphasis markers (CAPS, NEVER/ALWAYS) with higher compliance
- Repetition increases instruction adherence rather than creating noise
- `<critical>` XML tags are interpreted as high-priority markers

### Conflicts With
- Approaches that use concise, non-emphatic instructions
- The JIT context loading assumption (emphasis repetition increases context load)
- Research suggesting that excessive emphasis can be counterproductive

### Related Patterns
- NEVER/ALWAYS/MUST convention across all workflow files
- `<critical>` XML tags for highest-priority rules
- Header-then-XML repetition pattern
- Bold text and ALL CAPS for critical constraints

### Related Interceptions
- Emphasis markers as compliance interceptions
- Repetition as anti-drift interception

### Theory Linkage
- LLMs are instruction-fragile and require emphasis scaffolding
