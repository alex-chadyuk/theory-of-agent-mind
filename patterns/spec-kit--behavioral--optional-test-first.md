# Pattern: Optional Test-First

## Metadata
- **Framework**: Spec Kit
- **Domain**: behavioral
- **Pattern Type**: test-first
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/tasks-template.md
- **Lines**: 180-181
- **Quote**:
> - Tests (if included) MUST be written and FAIL before implementation
> - Models before services

### Additional Occurrences
- **templates/tasks-template.md, lines 7-8**: `**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.`
- **templates/tasks-template.md, lines 82-86**: `### Tests for User Story 1 (OPTIONAL - only if tests requested) > **NOTE: Write these tests FIRST, ensure they FAIL before implementation**`
- **templates/commands/tasks.md, lines 137-138**: `**Tests are OPTIONAL**: Only generate test tasks if explicitly requested in the feature specification or if user requests TDD approach.`
- **templates/commands/implement.md, lines 146**: `Follow TDD approach: Execute test tasks before their corresponding implementation tasks`
- **spec-driven.md, lines 308-319**: The SDD philosophy document describes a "Test-First Imperative" (Article III) as "NON-NEGOTIABLE" for the constitution example, but the actual task generation makes it optional

## Pattern Description

Spec Kit presents test-first development as a conditional pattern rather than a mandatory one. The tasks template and tasks command both state that tests are "OPTIONAL - only include them if explicitly requested." However, when tests ARE included, they MUST follow TDD discipline: tests must be written first and confirmed to fail before implementation code is written.

This creates a two-tier system:
1. **Whether to test**: optional, user-decided
2. **How to test (when chosen)**: mandatory TDD -- write first, fail first, then implement

The tension is notable: the SDD philosophy document describes test-first as "NON-NEGOTIABLE" in its example constitution, but the actual framework machinery makes it opt-in. This reflects a pragmatic choice to support diverse project types and team preferences.

## Underlying Theory

The framework acknowledges that mandatory TDD is contentious and may not suit all projects (exploratory prototypes, documentation-only features, simple configuration changes). By making TDD optional but rigorous when activated, the framework avoids alienating users who prefer different testing approaches while still providing strong TDD support for those who want it.

The "MUST fail before implementation" rule when TDD is active prevents a common agent failure mode: writing tests that are tailored to pass against already-written implementation, which produces tests with no verification power.

## Mechanism

### Structure
1. During task generation: check if tests are requested (in spec or user input)
2. If NOT requested: omit all test tasks from tasks.md
3. If requested: generate test tasks with the following constraints:
   a. Test tasks appear BEFORE implementation tasks within each story phase
   b. Tests are marked with [P] when they can run in parallel
   c. Each test task includes test file path
4. During implementation: if test tasks exist, execute them before implementation tasks
5. Tests must FAIL before implementation code is written

### Enforcement
- The "if tests requested" conditional appears in templates and commands
- When tests are present, the ordering rule "Tests before code" is hard-coded in the execution sequence
- implement.md's "Follow TDD approach" instruction activates only when test tasks exist

### Variations
- **Constitution-level TDD**: The example constitution in spec-driven.md makes TDD non-negotiable, but this is a per-project constitutional choice, not a framework-level mandate
- **Framework-level TDD**: Optional by default; user opts in via specification or explicit request
- **When active**: Strict TDD -- red (fail) -> green (implement) ordering

## Cross-References

### Relies On Assumptions
- That users are the best judges of whether their project needs TDD
- That mandatory TDD would reduce framework adoption without proportional quality benefit

### Protected By Interceptions
- The constitution system allows individual projects to make TDD mandatory at the project level
- When TDD is active, the task ordering enforces red-before-green

### Composes With Patterns
- spec-kit--behavioral--incremental-story-delivery (tests validate each story increment)
- spec-kit--organizational--phase-gated-implementation (test tasks are within story phases)

### Instances Across Frameworks
- Superpowers has test-first-iron-law: mandatory TDD with no opt-out
- Get-Shit-Done has tdd-detection-heuristic: tries to infer whether TDD is appropriate
- Spec Kit's approach is the most permissive of the three

### Theory Linkage
Reflects a pragmatic philosophy: the framework provides the machinery for best practices without mandating them. This is consistent with the framework report's assessment that Spec Kit is "moderately prescriptive with advisory extensions."

## Economic Attributes
- **Cost Tier**: high when active (tests add significant token usage), zero when inactive
- **When to Skip**: When the project is exploratory, a prototype, or when tests would be trivially simple
- **Tradeoff**: Flexibility at the cost of consistency -- some projects will skip testing that would have caught defects
