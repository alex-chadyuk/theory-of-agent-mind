# Pattern: Specification Validation Iteration Loop

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 126-216
- **Quote**:
> 6. **Specification Quality Validation**: After writing the initial spec, validate it against quality criteria:
>    a. **Create Spec Quality Checklist**: Generate a checklist file at `FEATURE_DIR/checklists/requirements.md` [...]
>    b. **Auto-validate**: Review each checklist item against the spec:
>       - Mark as `[X]` items that the spec satisfies
>       - Leave as `[ ]` items the spec fails
>    c. **If any items fail**:
>       - Update the spec to address the failing items
>       - Re-validate (repeat steps b-c, maximum 3 iterations)
>    d. Write the final checklist status

### Additional Occurrences
- **templates/commands/implement.md, lines 54-83**: Checklist status check before implementation creates a similar validate-before-proceed pattern, though it escalates to the user rather than self-correcting.
- **templates/commands/plan.md, lines 67-70**: Constitution check can produce ERROR requiring plan revision, though this is a single pass rather than an iterative loop.

## Pattern Description

The specify command contains an embedded iterative refinement loop: after generating the initial specification, the agent creates a quality checklist, validates the spec against it, and if any items fail, revises the specification and re-validates. This loop is bounded to 3 iterations maximum. The loop is entirely self-contained -- the agent performs both the validation and the correction without human involvement.

This is the only command in Spec Kit that contains a self-correcting iteration loop. Other commands use single-pass generation with post-hoc quality checks (plan: constitution check, implement: checklist status check). The specify command's loop reflects the framework's belief that specification quality is worth investing iterative cycles in, while planning and implementation quality are assessed but not automatically corrected.

## Underlying Theory

First-draft specifications are rarely complete or high-quality. Rather than asking the agent to produce a perfect specification in one pass (which it will fail at) or asking the user to review and provide feedback (which is slow), the framework builds a feedback loop where the agent reviews its own output against structured criteria and self-corrects. The 3-iteration cap prevents infinite loops while allowing meaningful improvement.

This is a form of automated self-review: the agent generates, evaluates, and revises its own work before presenting it to the human. It reduces the human review burden by catching and fixing obvious quality issues automatically.

## Mechanism

### Structure
```
1. Generate initial specification
2. Create quality checklist
3. LOOP (max 3 iterations):
   a. Validate spec against checklist
   b. Mark passing/failing items
   c. IF all items pass -> EXIT loop
   d. IF items fail -> Revise spec to address failures
   e. Go to step a
4. Write final spec and checklist status
```

### Enforcement
- Embedded in the specify command's numbered execution flow (step 6)
- The 3-iteration maximum is stated as a hard constraint
- Checklist items provide objective (if imperfect) validation criteria
- The checklist file is persisted, making the quality assessment auditable

### Variations
- **Self-correcting** (specify): Agent fixes its own failures, bounded to 3 iterations
- **Human-escalating** (implement): Checklist failure surfaces to user with "proceed anyway?" prompt
- **Single-pass gate** (plan): Constitution check produces ERROR but no iteration loop

## Cross-References

### Relies On Assumptions
- spec-kit--development-workflow--specification-quality-prevents-implementation-rework (justifies the investment in specification iteration)
- That LLMs can meaningfully improve a specification when given specific failing criteria

### Protected By Interceptions
- The 3-iteration maximum prevents infinite self-correction loops
- The checklist format provides structured criteria rather than subjective quality assessment

### Composes With Patterns
- spec-kit--cognitive--checklists-as-unit-tests-for-english (the checklist is the quality measure)
- spec-kit--organizational--linear-pipeline-with-soft-gates (the iteration loop is within a pipeline stage)
- spec-kit--organizational--artifact-cascade (the spec is the first artifact in the cascade, so its quality propagates)

### Instances Across Frameworks
- **Get-Shit-Done**: Plan-check-replan loop (similar structure: planner -> checker -> iterate max 3 before execution)
- **Superpowers**: Two-stage review (spec compliance then code quality, but no automated self-correction)

### Theory Linkage
- Implements the principle that automated self-review is more cost-effective than human review for catching obvious quality issues. The human's time is reserved for genuinely difficult judgment calls, while routine quality checks are automated.
