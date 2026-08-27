# Pattern: Specification-Heavy, Implementation-Light Resource Allocation

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: spec-driven.md
- **Lines**: 1-15
- **Quote**:
> Spec-Driven Development (SDD) inverts this power structure. Specifications don't serve code -- code serves specifications. The Product Requirements Document (PRD) isn't a guide for implementation; it's the source that generates implementation. Technical plans aren't documents that inform coding; they're precise definitions that produce code.

### Additional Occurrences
- **templates/commands/specify.md**: 310 lines of detailed instruction with validation loops (max 3 iterations), structured taxonomies, NEEDS CLARIFICATION mechanisms, success criteria guidelines, and quality checklists.
- **templates/commands/clarify.md**: 184 lines dedicated solely to resolving ambiguities in the specification, with a full taxonomy scan (lines 36-86) covering 11 categories of specification quality.
- **templates/commands/checklist.md**: 299 lines for creating "unit tests for English" -- testing the quality of the specification itself, not the implementation.
- **templates/commands/plan.md**: 160 lines for translating specs into technical plans with research phases and constitution checks.
- **templates/commands/implement.md**: 202 lines, but the core execution logic is only lines 137-169 ("Execute implementation following the task plan... Phase-by-phase execution"). The majority of the file is pre-execution checks (checklists, context loading, ignore file setup) rather than implementation guidance.
- **templates/commands/implement.md, lines 6-7**: `description: Execute the implementation plan by processing and executing all tasks defined in tasks.md` -- the implementation command's job is to "execute" a plan, not to reason about what to build.
- **spec-driven.md, lines 49-50**: "Specifications as the Lingua Franca: The specification becomes the primary artifact. Code becomes its expression in a particular language and framework."

## Pattern Description

Spec Kit allocates its cognitive budget asymmetrically: the specification phase receives far more structural support, validation mechanisms, and iterative refinement than the implementation phase. The framework dedicates 3 full commands to specification quality (specify, clarify, checklist) plus 1 for specification-to-plan analysis (analyze), but only 1 command for the entire implementation lifecycle. Moreover, the specification commands include validation loops (max 3 iterations in specify), structured taxonomies (11-category coverage scan in clarify), recommendation systems, and interactive refinement. The implementation command has none of these -- it is "execute tasks phase by phase."

Quantitatively:
- **Pre-implementation commands**: specify (310 lines) + clarify (184 lines) + plan (160 lines) + tasks (204 lines) + analyze (188 lines) + checklist (299 lines) = ~1,345 lines of prompt instruction
- **Implementation command**: implement (202 lines), of which ~30 lines are actual execution guidance
- **Ratio**: approximately 45:1 in specification vs. implementation instruction density

This is the economic expression of the SDD philosophy: if the specification is precise enough, implementation becomes mechanical translation rather than creative problem-solving.

## Underlying Theory

Spec Kit's economic theory is that the cost of fixing defects increases exponentially as they move downstream. A specification ambiguity caught during clarify costs a few tokens to resolve. The same ambiguity caught during implementation costs a rework cycle. The same ambiguity caught in production costs orders of magnitude more.

By front-loading investment into specification quality, the framework aims to minimize total lifecycle cost. The implementation phase is deliberately lightweight because, if the specification and plan are correct, implementation should be a deterministic process.

This theory also implies that LLMs are better at specification reasoning (with sufficient prompting) than at autonomous implementation reasoning. The framework invests in constraining the specification phase because that is where LLM judgment has the highest leverage and where errors are cheapest to correct.

## Mechanism

### Structure
```
Specification Phase (heavy investment):
  specify:  template constraints + validation loops (max 3) + quality checklist
  clarify:  11-category taxonomy scan + 5-question interactive refinement
  checklist: domain-specific "unit tests for English" (unlimited instances)

Planning Phase (medium investment):
  plan:     research agents + constitution gates + design artifact generation
  tasks:    dependency ordering + parallel marking + user-story decomposition
  analyze:  cross-artifact consistency scan with severity classification

Implementation Phase (light investment):
  implement: load context -> check checklists -> execute tasks phase by phase
```

### Enforcement
- The specification commands enforce quality through structural mechanisms (checklists, caps, loops)
- The implementation command enforces quality only through pre-execution checks (checklist gate, context loading) -- once execution begins, there are no mid-implementation quality gates
- The tasks.md template provides the implementation structure, but the implement command's guidance for how to execute each task is minimal

### Variations
- With all optional quality layers active, the specification-to-implementation instruction ratio exceeds 50:1
- With optional layers skipped, it drops to approximately 10:1 (specify + plan + tasks vs. implement)
- In both cases, the implementation phase remains structurally thinner

## Cross-References

### Relies On Assumptions
- That specification quality is the primary determinant of implementation quality
- That implementation is a mostly mechanical translation process if specifications are precise enough
- That LLMs can reliably execute implementation tasks given sufficient context from the spec/plan/tasks pipeline

### Protected By Interceptions
- The validation loops in specify.md prevent low-quality specs from reaching implementation
- The constitution check in plan.md prevents architectural violations from reaching implementation
- The checklist gate in implement.md provides a final quality check before execution

### Composes With Patterns
- spec-kit--economic--optional-quality-layers (optional layers amplify the spec-side investment further)
- spec-kit--economic--bounded-questioning-as-cost-control (the questioning caps are within the specification phase)
- spec-kit--economic--constitution-as-amortized-investment (constitution investment is part of the front-loaded specification effort)

### Instances Across Frameworks
- **Superpowers**: Also specification-heavy, but with significant implementation-phase investment (TDD enforcement, two-stage review, delete-and-restart). The implementation phase has quality mechanisms that Spec Kit lacks.
- **Get-Shit-Done (GSD)**: More balanced allocation. Dream extraction and planning are heavy, but the implementation phase has wave-based execution, verification at every gate, deviation rules, and checkpoint pauses. Implementation gets substantial cognitive support.

### Theory Linkage
Aligns with the "cost of change" curve from software engineering economics (Boehm's constructive cost model). Defects found during requirements cost 1x to fix; during design, 5x; during implementation, 10x; in production, 100x. Spec Kit's investment pattern matches this curve by concentrating effort where fixes are cheapest.

## Economic Attributes
- **Cost Tier**: high upfront (specification), low downstream (implementation)
- **When to Skip**: The asymmetry cannot be bypassed -- it is the framework's core architecture. However, the optional quality layers (clarify, checklist, analyze) allow scaling the specification investment up or down.
- **Tradeoff**: Front-loaded cost for lower total lifecycle cost. Sacrifices implementation-phase adaptability -- if the specification was wrong despite all the validation, the implementation phase has minimal self-correction capability. The implement command does not include mechanisms for detecting or recovering from spec-level errors during execution.
