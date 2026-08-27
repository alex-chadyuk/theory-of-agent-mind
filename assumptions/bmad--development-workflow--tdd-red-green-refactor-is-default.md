# Assumption: TDD (Red-Green-Refactor) Is the Default Development Methodology

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 263-281
- **Quote**:
> <step n="5" goal="Implement task following red-green-refactor cycle">
>     <action>Plan implementation following red-green-refactor cycle</action>
>     <!-- RED PHASE -->
>     <action>Write FAILING tests first for the task/subtask functionality</action>
>     <action>Confirm tests fail before implementation - this validates test correctness</action>
>     <!-- GREEN PHASE -->
>     <action>Implement MINIMAL code to make tests pass</action>
>     <action>Run tests to confirm they now pass</action>
>     <!-- REFACTOR PHASE -->
>     <action>Improve code structure while keeping tests green</action>

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, Lines 28-30
> - All existing and new tests must pass 100% before story is ready for review.
> - Every task/subtask must be covered by comprehensive unit tests before marking an item complete.

- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, Lines 295-308
> <step n="6" goal="Author comprehensive tests">
>   <action>Create unit tests for business logic and core functionality</action>
>   <action>Add integration tests for component interactions</action>
>   <action>Include end-to-end tests for critical user flows</action>

- **File**: src/bmm-skills/4-implementation/bmad-agent-qa/SKILL.md, Lines 22-23
> - Generate API and E2E tests for implemented code.
> - Tests should pass on first run.

## The Assumption

BMAD assumes that TDD's red-green-refactor cycle is the correct methodology for AI-driven development. The dev-story workflow prescribes this sequence as Step 5: write failing tests first (RED), implement minimal code to pass (GREEN), then refactor while maintaining green tests (REFACTOR). This is not a suggestion but a step-by-step procedural requirement embedded in the workflow XML. The agent is further required to "confirm tests fail before implementation" and to never "proceed to next task until current task/subtask is complete AND tests pass."

## Why This Is an Assumption

TDD is one of several valid development methodologies. Many professional developers (and many successful projects) do not use strict TDD. Alternatives include: implementation-first-then-test, BDD with acceptance tests only, spike-then-test exploratory development, or minimal testing for rapid prototyping. For AI agents specifically, TDD may be suboptimal if the agent produces tests and code simultaneously in its internal planning, and the red-green sequence is a formality. A framework making the opposite assumption might let the agent choose its own development strategy, or optimize for speed by writing implementation and tests together.

## Implications

The TDD requirement doubles the test execution overhead: tests must run once to confirm failure (red), then again to confirm passage (green), then a full regression suite runs after refactoring. For an AI agent that may be executing dozens of tasks per story, this creates significant execution time. The framework also separates test authoring into two steps (Step 5 for task-level tests, Step 6 for comprehensive tests), creating a test-heavy workflow. The QA agent (Quinn) exists as an additional testing layer, further reinforcing the test-centricity of the methodology.

## Dependencies and Conflicts

### Depends On
- Test frameworks are available and configured in the project
- The agent can write meaningful failing tests before implementation
- Red-green-refactor produces better quality than implementation-first approaches
- Test execution time is acceptable for the workflow

### Conflicts With
- Implementation-first development methodologies
- Rapid prototyping without tests
- Frameworks that let agents choose their own development strategy
- Projects without test infrastructure

### Related Patterns
- Red-green-refactor step sequence in dev-story
- Separate test authoring step (Step 6)
- Full regression suite requirement after each task
- QA agent (Quinn) as additional testing layer

### Related Interceptions
- "NEVER proceed to next task until current task/subtask is complete AND tests pass"
- Validation gates requiring tests to "ACTUALLY EXIST and PASS 100%"

### Theory Linkage
- TDD as a mechanism for constraining agent scope and verifying correctness
- Tests as the primary quality verification mechanism for AI-generated code
