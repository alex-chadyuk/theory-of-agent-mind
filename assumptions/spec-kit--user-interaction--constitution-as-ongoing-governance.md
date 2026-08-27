# Assumption: Users Will Establish and Maintain a Project Constitution as Ongoing Governance

## Metadata
- **Framework**: spec-kit
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/constitution.md
- **Lines**: 30-43
- **Quote**:
> 2. Collect/derive values for placeholders:
>    - If user input (conversation) supplies a value, use it.
>    - Otherwise infer from existing repo context (README, docs, prior constitution versions if embedded).
>    - `CONSTITUTION_VERSION` must increment according to semantic versioning rules:
>      - MAJOR: Backward incompatible governance/principle removals or redefinitions.
>      - MINOR: New principle/section added or materially expanded guidance.
>      - PATCH: Clarifications, wording, typo fixes, non-semantic refinements.

### Supporting Evidence
- **File**: templates/commands/constitution.md, lines 44-52 — Consistency propagation: "Read `.specify/templates/plan-template.md` and ensure any 'Constitution Check' or rules align with updated principles / Read `.specify/templates/spec-template.md' for scope/requirements alignment"
- **File**: spec-driven.md, lines 276-277 — "At the heart of SDD lies a constitution -- a set of immutable principles that govern how specifications become code."
- **File**: spec-driven.md, lines 385-395 — "While principles are immutable, their application can evolve: Section 4.2: Amendment Process / Modifications to this constitution require: Explicit documentation of the rationale for change / Review and approval by project maintainers / Backwards compatibility assessment"
- **File**: templates/commands/plan.md, lines 67-68 — "Load context: Read FEATURE_SPEC and `/memory/constitution.md`" — constitution is read during every plan creation.
- **File**: templates/commands/analyze.md, lines 24-25 — "**Constitution Authority**: The project constitution (`/memory/constitution.md`) is **non-negotiable** within this analysis scope."

## The Assumption

Spec Kit assumes users will create and actively maintain a project constitution — a versioned set of governing principles that shape all subsequent specifications and plans. The constitution is not a one-time setup artifact but a living document with semantic versioning, amendment processes, and consistency propagation across dependent templates. The framework assumes users understand governance concepts (principles, amendments, ratification dates, version bumps) and will invest in maintaining this governance layer as their project evolves.

## Why This Is an Assumption

Many developers, especially solo practitioners or small teams, may find constitution management excessive overhead. The governance language (ratification, amendments, backwards compatibility assessment) borrows from organizational governance, which may feel alien to individual developers building personal projects. A framework making a different assumption might use simpler project settings or configuration files instead of a full governance framework with versioning and propagation requirements.

## Implications

The constitution creates a powerful constraint mechanism — every plan must pass a "constitution check" gate, and the analyze command treats constitution violations as CRITICAL. But this power comes at a cost: users must invest time in defining meaningful principles upfront, and the consistency propagation step (which checks all templates and commands for alignment) adds overhead to every constitution update. If users create a perfunctory constitution with vague principles, the constitution check gates become meaningless. If users skip the constitution entirely, the plan command will either fail or produce plans without governance alignment.

## Dependencies and Conflicts

### Depends On
- Users understand the value of governance principles for software projects
- Users can articulate meaningful, testable principles (not vague aspirations)
- Users will revisit and amend the constitution as project needs change
- The semantic versioning of governance principles provides actual value

### Conflicts With
- Lightweight project setup workflows (minimal configuration)
- Solo developer contexts where governance overhead is unjustified
- Rapid prototyping where principles are premature

### Related Patterns
- Constitution-as-architectural-DNA pattern
- Constitution check gates in plan command
- Semantic versioning for governance documents
- Consistency propagation across dependent templates

### Related Interceptions
- Plan command's "Constitution Check" gate enforces alignment
- Analyze command treats constitution violations as CRITICAL severity
- Constitution command's consistency propagation checks all templates
