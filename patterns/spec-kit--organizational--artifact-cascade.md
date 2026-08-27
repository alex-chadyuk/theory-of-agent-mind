# Pattern: Artifact Cascade

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: artifact-cascade
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/plan-template.md
- **Lines**: 38-47
- **Quote**:
> ```text
> specs/[###-feature]/
> +-- plan.md              # This file (/speckit.plan command output)
> +-- research.md          # Phase 0 output (/speckit.plan command)
> +-- data-model.md        # Phase 1 output (/speckit.plan command)
> +-- quickstart.md        # Phase 1 output (/speckit.plan command)
> +-- contracts/           # Phase 1 output (/speckit.plan command)
> +-- tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
> ```

### Additional Occurrences
- **templates/commands/tasks.md, lines 62-74**: Tasks command reads from spec.md (required), plan.md (required), and optionally data-model.md, contracts/, research.md, quickstart.md
- **templates/commands/implement.md, lines 86-91**: Implement reads tasks.md (required), plan.md (required), and optionally data-model.md, contracts/, research.md, quickstart.md
- **templates/commands/plan.md, lines 64-65**: Plan reads FEATURE_SPEC and constitution
- **templates/commands/analyze.md, lines 42-67**: Analyze reads spec.md, plan.md, tasks.md, and constitution for cross-artifact consistency

## Pattern Description

Spec Kit creates a cascade of artifacts where each constrains the next:

```
constitution.md
    |
    v
spec.md  --->  plan.md  --->  tasks.md  --->  implementation
                  |
                  +---> research.md
                  +---> data-model.md
                  +---> contracts/
                  +---> quickstart.md
```

Each downstream artifact reads and is constrained by upstream artifacts. The plan command reads spec.md and constitution.md. The tasks command reads plan.md and spec.md. The implement command reads tasks.md, plan.md, and all design documents. This creates a traceable chain from user requirements through technical design to executable tasks.

The cascade also includes intermediate artifacts produced during the plan phase: research.md (technical decisions), data-model.md (entity definitions), contracts/ (interface specifications), and quickstart.md (validation scenarios). These intermediate artifacts are optional inputs to downstream commands -- they enrich the task generation and implementation but are not strictly required.

## Underlying Theory

In unconstrained agent pipelines, each stage might make decisions that contradict earlier stages. A plan might introduce technologies not justified by the specification. Tasks might omit requirements. Implementation might deviate from the plan. The artifact cascade prevents this by making each stage explicitly read and reference its upstream artifacts.

The cascade also provides traceability: any implementation decision can be traced back through tasks -> plan -> spec -> constitution. This is essential for the analyze command, which checks cross-artifact consistency by building semantic models from all three core artifacts.

## Mechanism

### Structure
1. Constitution: defines governing principles (upstream of everything)
2. Spec: defines user requirements, stories, success criteria (reads constitution context)
3. Plan: defines technical approach (reads spec + constitution)
   - Research: resolves NEEDS CLARIFICATION from spec
   - Data Model: extracts entities from spec
   - Contracts: defines interfaces based on spec requirements
   - Quickstart: captures validation scenarios from spec
4. Tasks: breaks plan into executable steps (reads plan + spec + all design docs)
5. Implementation: executes tasks (reads tasks + plan + all design docs)

### Enforcement
- Each command's "Load context" step specifies exactly which upstream artifacts to read
- Required vs. optional artifacts are explicitly marked (REQUIRED vs. IF EXISTS)
- The analyze command validates cross-artifact consistency
- Tasks must include file paths and story labels that trace back to spec and plan

### Variations
- **Required cascade**: spec -> plan -> tasks -> implement (all required at each stage)
- **Enrichment cascade**: research, data-model, contracts, quickstart (optional at downstream stages)
- **Validation cascade**: analyze reads all three core artifacts simultaneously for consistency

## Cross-References

### Relies On Assumptions
- That upstream artifacts are stable enough to constrain downstream work
- That cross-artifact consistency is verifiable

### Protected By Interceptions
- Prerequisite scripts verify required artifacts exist before commands proceed
- The analyze command detects and reports cross-artifact inconsistencies

### Composes With Patterns
- spec-kit--organizational--constitution-as-cascade-anchor (constitution is the top of the cascade)
- spec-kit--organizational--linear-pipeline-with-soft-gates (the pipeline produces artifacts in cascade order)
- spec-kit--behavioral--template-before-generation (templates define the structure of each cascade artifact)

### Instances Across Frameworks
- Get-Shit-Done has a lighter cascade: vision -> plan -> tasks (fewer intermediate artifacts)
- Superpowers has no formal artifact cascade; context is passed through agent memory

### Theory Linkage
Implements requirements traceability -- a classical software engineering practice of linking requirements through design to implementation. Each artifact is a refinement of the previous one, with the cascade providing a verifiable chain of custody for design decisions.
