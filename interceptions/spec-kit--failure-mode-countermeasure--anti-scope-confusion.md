# Interception: Anti-Scope-Confusion Defense

## Metadata
- **Framework**: Spec Kit
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLMs mixing specification-level concerns with implementation-level concerns
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: templates/commands/specify.md
- **Lines**: 252-254
- **Quote**:
> Focus on **WHAT** users need and **WHY**.
> Avoid HOW to implement (no tech stack, APIs, code structure).

- **File**: templates/commands/checklist.md
- **Lines**: 194-209
- **Quote**:
> **ABSOLUTELY PROHIBITED**: [implementation-testing verbs and patterns]
> **REQUIRED PATTERNS**: [requirements-quality patterns]

- **File**: templates/commands/specify.md
- **Lines**: 288-310
- **Quote**:
> **Bad examples** (implementation-focused):
> - "API response time is under 200ms" (too technical)
> - "Database can handle 1000 TPS" (implementation detail)
> - "React components render efficiently" (framework-specific)
> - "Redis cache hit rate above 80%" (technology-specific)

## The Interception

### Trigger
This is a composite countermeasure that activates across multiple commands whenever the agent conflates specification concerns with implementation concerns. The triggers include: generating technology-specific requirements, embedding implementation details in success criteria, and producing implementation test cases in checklists.

### Redirect
The countermeasure operates through three coordinated defenses:
1. **WHAT/HOW separation** (specify): Direct prohibition of implementation details with audience reframing (business stakeholders, not developers)
2. **PROHIBITED/REQUIRED patterns** (checklist): Vocabulary-level constraints that block implementation language in checklists
3. **Success criteria filter** (specify): Contrastive examples showing how to transform implementation metrics into user-facing outcomes

### Mechanism
Multi-layered prompt text defense that targets the scope confusion failure at three levels: conceptual framing (WHAT vs. HOW), vocabulary constraints (prohibited verbs and terms), and concrete examples (bad/good transformations). Each layer catches failures that slip through the others: the conceptual framing catches high-level scope confusion, the vocabulary constraints catch specific language patterns, and the examples catch borderline cases.

## Failure Mode Analysis

### What Goes Wrong Without This
The specification becomes a disguised implementation plan. Instead of describing what users need, it prescribes React components, REST endpoints, database schemas, and caching strategies. This eliminates the planning phase's value (architecture decisions are already embedded in the spec) and locks the project into technology choices before alternatives are evaluated. The linear pipeline (specify -> plan -> tasks -> implement) degenerates into a single-phase process where the spec is the plan.

### How Common Is This Failure
Extremely common. This is the core behavioral assumption underlying Spec Kit's entire design philosophy (see `spec-kit--llm-behavior--llms-conflate-what-and-how`). The framework's structural separation of specification and planning into distinct commands is itself a response to this failure mode. The multi-layered defense within commands reinforces what the command structure provides at the process level.

### Model Specificity
Applies to all LLMs. Technical training data does not maintain clear boundaries between requirements and implementation, causing models to reproduce the conflation found in their training data. No evidence of model-specific tuning.

## Layering

### Layer Depth
Composite countermeasure with three first-order layers and one structural layer (the specify/plan command separation). The structural layer is the strongest defense because it operates at the process level, while the prompt-text layers operate within individual commands.

### Related Interceptions
- What-not-how enforcement (thought interception component)
- Anti-implementation-testing in checklists (thought interception component)
- Success criteria technology filter (thought interception component)
- Constitution supremacy (may enforce scope separation through governance)

### Guards Pattern
- `spec-kit--cognitive--what-not-how-separation`
- `spec-kit--cognitive--checklists-as-unit-tests-for-english`

### Based On Assumption
- `spec-kit--llm-behavior--llms-conflate-what-and-how`
- `spec-kit--development-workflow--specification-quality-prevents-implementation-rework`
- `spec-kit--development-workflow--linear-pipeline-is-optimal-process`

## Effectiveness

### Evidence of Effectiveness
The three-layer defense addresses the failure at different abstraction levels: conceptual (WHAT/HOW), linguistic (prohibited verbs), and exemplary (bad/good pairs). The Specification Quality Validation checklist in specify.md (line 139: "No implementation details") provides a self-check layer. The analyze command's detection passes (ambiguity, inconsistency) can catch scope confusion that survived through specification and planning.

### Potential Weaknesses
The defense operates entirely within individual commands and cannot prevent scope confusion at the process level (e.g., a user who provides implementation details in their feature description). The "user input primacy" directive means the agent must "consider" user-provided technology choices even if they violate the WHAT/HOW boundary. Also, the plan command necessarily introduces implementation details, and the boundary between "specification-level constraints" and "implementation details" is not always clear (e.g., "must support offline mode" is both a requirement and an architectural constraint).

### Comparable Approaches
BMAD separates concerns through persona specialization (BA does specs, Architect does plans). Get-Shit-Done uses artifact pipeline precedence where specs precede plans. Superpowers does not explicitly enforce this separation. Spec Kit's approach is the most linguistically detailed, with vocabulary-level constraints and contrastive examples.
