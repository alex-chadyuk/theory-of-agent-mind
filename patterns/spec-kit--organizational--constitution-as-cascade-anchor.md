# Pattern: Constitution as Cascade Anchor

## Metadata
- **Framework**: Spec Kit
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/plan.md
- **Lines**: 65, 68-69
- **Quote**:
> Load context: Read FEATURE_SPEC and `/memory/constitution.md`. Load IMPL_PLAN template (already copied).
> ...
> Fill Constitution Check section from constitution
> Evaluate gates (ERROR if violations unjustified)

### Additional Occurrences
- **templates/plan-template.md, lines 32-34**: `## Constitution Check *GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*`
- **templates/commands/analyze.md, lines 23-24**: `**Constitution Authority**: The project constitution is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL`
- **templates/commands/analyze.md, lines 99-101**: `#### D. Constitution Alignment - Any requirement or plan element conflicting with a MUST principle - Missing mandated sections or quality gates from constitution`
- **templates/commands/constitution.md, lines 45-51**: Consistency propagation checklist: reads plan-template, spec-template, tasks-template, and all command files to ensure alignment with updated principles
- **spec-driven.md, lines 275-405**: Extensive description of "The Constitutional Foundation: Enforcing Architectural Discipline"

## Pattern Description

The project constitution (`/memory/constitution.md`) serves as the immutable anchor for all downstream artifacts. It is loaded during the plan command and used to evaluate constitution gates -- checklist items that must pass before research can begin and must be re-checked after design. The analyze command treats constitution conflicts as automatically CRITICAL severity. The constitution command itself includes a consistency propagation step that verifies all templates and commands align with updated principles.

This creates a hierarchy of authority: constitution > specification > plan > tasks > implementation. No downstream artifact may contradict the constitution without explicit justification documented in the "Complexity Tracking" section of the plan.

## Underlying Theory

Without a stable reference point, each pipeline stage might make decisions that conflict with project principles. The constitution acts as an architectural DNA that ensures consistency across all generated artifacts. The SDD philosophy describes this as providing "Consistency Across Time" (code follows same principles regardless of when generated), "Consistency Across LLMs" (different AI models produce compatible code), and "Architectural Integrity" (every feature reinforces system design).

The immutability of constitutional principles (changeable only through an explicit amendment process with version bumping) prevents gradual drift where accumulated small compromises erode architectural quality.

## Mechanism

### Structure
1. `/speckit.constitution` creates or updates the constitution with versioned principles
2. Each principle uses declarative MUST/SHOULD language
3. During `/speckit.plan`: constitution is loaded and gates are evaluated
4. Gate failure: ERROR unless violation is justified in Complexity Tracking table
5. After Phase 1 design: gates are re-checked (two-pass validation)
6. During `/speckit.analyze`: constitution conflicts are automatically CRITICAL severity
7. During `/speckit.constitution` updates: consistency propagation reads all templates and commands to verify alignment

### Enforcement
- Plan template includes a mandatory "Constitution Check" section with GATE annotation
- Two-pass gate checking (pre-research and post-design) in the plan command
- analyze.md assigns CRITICAL severity to all constitution conflicts
- constitution.md's consistency propagation checklist verifies downstream alignment after updates
- Semantic versioning of constitution (MAJOR/MINOR/PATCH) tracks change significance

### Variations
- **Plan-level**: Constitution gates with justification option (Complexity Tracking)
- **Analysis-level**: Constitution conflicts are non-negotiable CRITICAL issues
- **Update-level**: Amendments trigger consistency propagation across all templates and commands

## Cross-References

### Relies On Assumptions
- That project principles can be meaningfully codified as constitutional articles
- That constitution compliance is verifiable by an LLM

### Protected By Interceptions
- Gate failures in plan.md produce ERRORs
- CRITICAL severity in analyze.md ensures constitution violations are surfaced prominently
- Amendment procedure with version bumping prevents silent constitution changes

### Composes With Patterns
- spec-kit--organizational--artifact-cascade (constitution is the first artifact in the cascade)
- spec-kit--organizational--linear-pipeline-with-soft-gates (constitution gates are within the pipeline)
- spec-kit--behavioral--checklist-before-implementation (constitution gates are a type of pre-implementation check)

### Instances Across Frameworks
- Superpowers embeds principles in the system prompt rather than a separate constitution file
- Get-Shit-Done has no formal constitution mechanism
- Spec Kit's constitution system is the most sophisticated governance mechanism among analyzed frameworks

### Theory Linkage
Implements architectural governance -- a set of binding constraints that preserve system integrity across multiple development episodes. Analogous to constitutional law in political systems: principles that constrain ordinary legislation.

## Economic Attributes
- **Cost Tier**: low -- loading and checking the constitution costs minimal tokens
- **When to Skip**: Never; constitution loading is mandatory in the plan command
- **Tradeoff**: Constitutional rigidity may slow down exploration or prototyping where principles are not yet established. The framework mitigates this by allowing constitution creation to be the first step, but a poorly defined constitution could over-constrain downstream work.
