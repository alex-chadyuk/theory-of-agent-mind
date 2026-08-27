# Pattern: Testing as Optional Cost (Opt-In TDD)

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/tasks.md
- **Lines**: 137-138
- **Quote**:
> **Tests are OPTIONAL**: Only generate test tasks if explicitly requested in the feature specification or if user requests TDD approach.

### Additional Occurrences
- **templates/tasks-template.md, lines 8-9**: `**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.`
- **templates/tasks-template.md, lines 82-83**: `### Tests for User Story 1 (OPTIONAL - only if tests requested)` -- repeated for every user story phase with the warning emoji.
- **templates/commands/implement.md, lines 151-152**: `**Tests before code**: If you need to write tests for contracts, entities, and integration scenarios` -- the conditional "if" makes TDD conditional.
- **templates/tasks-template.md, lines 181-182**: `Within Each User Story: Tests (if included) MUST be written and FAIL before implementation` -- TDD discipline is enforced only when tests are opted into.
- **knowledge-base/frameworks/spec-kit.md, lines 33-34**: "Testing approach (TDD is optional, not mandatory)"
- **spec-driven.md, lines 307-320**: The constitution example includes `Article III: Test-First Imperative` marked as "NON-NEGOTIABLE" -- but this is shown as an example constitution for the Spec Kit project itself, not a mandatory rule for all projects using Spec Kit. User-created constitutions may or may not include TDD.

## Pattern Description

Spec Kit treats testing as an optional cost that users opt into rather than a mandatory quality investment. Test tasks are only generated if "explicitly requested in the feature specification" or if the user "requests TDD approach." When tests are included, TDD discipline is enforced (tests must be written first and fail before implementation). But the default is no tests.

This is a stark economic choice: the framework considers the cost of mandatory testing too high for its target audience's range of use cases. A simple prototype, an internal tool, or a spike does not need the same testing investment as a production service. By making testing opt-in, Spec Kit avoids imposing this cost on projects where the return would be negative.

The pattern is nuanced: when tests are opted in, the framework enforces full TDD discipline ("MUST be written and FAIL before implementation"). It is not a half-measure -- it is binary. Either you invest in TDD properly, or you skip it entirely. There is no "write some tests after implementation" middle ground in the framework's design.

## Underlying Theory

Two economic beliefs drive this pattern:

1. **Testing cost is context-dependent.** For a production API, tests have massive positive ROI (catching regressions, enabling refactoring, documenting behavior). For a one-off script or an exploratory prototype, tests have negative ROI (the code will be thrown away or rewritten). A framework that mandates TDD for all contexts imposes costs that exceed benefits for some users.

2. **Constitution as customization mechanism.** Spec Kit delegates the TDD-mandatory decision to the project constitution. If a team wants mandatory TDD, they encode it in their constitution (as shown in the example with Article III). This means testing policy is a per-project economic decision, not a framework-wide mandate.

## Mechanism

### Structure
```
Default (no opt-in):
  tasks.md generated WITHOUT test tasks
  implement.md executes implementation tasks only
  No test-related overhead in pipeline

Opted-in (TDD):
  tasks.md generated WITH test tasks marked [P] per user story
  Tests ordered BEFORE implementation tasks
  implement.md follows TDD: "test files in order: contract -> integration -> e2e -> unit"
  Tests MUST FAIL before implementation (red-green-refactor)
```

### Enforcement
- **Default enforcement**: tasks.md task generation rules skip test tasks unless explicitly requested
- **Opt-in enforcement**: When tests are requested, they are placed before implementation tasks in each phase and must fail first (TDD discipline)
- **Constitution enforcement**: If the project constitution mandates TDD, the plan command's constitution check gate would flag missing test tasks

### Variations
- **No tests**: The common case for exploratory work, prototypes, internal tools
- **TDD with contract tests**: Full discipline with contract, integration, and unit test layers
- **Constitution-mandated TDD**: The example constitution includes Article III making TDD non-negotiable for that specific project

## Cross-References

### Relies On Assumptions
- That users (or their project constitution) can correctly determine when testing is worth the investment
- That the specification quality from the spec pipeline is sufficient to produce correct implementation even without tests
- That post-hoc testing can be added later if the project evolves to need it

### Protected By Interceptions
- Constitution check in plan.md can enforce TDD if the constitution requires it
- When TDD is opted in, the task ordering forces test-first discipline (no half-measures)

### Composes With Patterns
- spec-kit--economic--optional-quality-layers (testing is another dimension of the quality dial)
- spec-kit--economic--specification-heavy-implementation-light (testing would add weight to the implementation phase)
- spec-kit--economic--constitution-as-amortized-investment (constitution can mandate TDD for specific projects)

### Instances Across Frameworks
- **Superpowers**: TDD is "NON-NEGOTIABLE" and "iron law." The framework's constitution example includes `Article III: Test-First Imperative` as an immutable principle. Tests are never optional. This represents a fixed-cost quality investment that Spec Kit explicitly rejects as a default.
- **Get-Shit-Done (GSD)**: Includes TDD detection heuristic (cognitive pattern) that infers whether the project uses TDD from existing test files. Verification at every gate is mandatory, but TDD is adaptive to the project context rather than mandated or fully optional.

### Theory Linkage
Implements the economic principle of option value. By not mandating tests, the framework preserves the option to add them later at lower cost than removing mandated tests would incur. The constitution mechanism allows teams to exercise this option per-project.

## Economic Attributes
- **Cost Tier**: zero (when skipped) to high (when TDD is fully opted-in with contract + integration + unit test layers)
- **When to Skip**: Exploratory spikes, prototypes, one-off tools, projects where the specification pipeline provides sufficient quality assurance
- **Tradeoff**: Reduces default pipeline cost by eliminating testing overhead. Sacrifices regression protection and documentation-through-tests. Risk is mitigated by the specification pipeline's quality mechanisms, but implementation bugs that would be caught by tests may reach production.
