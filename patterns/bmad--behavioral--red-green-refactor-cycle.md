# Pattern: Red-Green-Refactor Cycle

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: test-first
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 263-291
- **Quote**:
> <step n="5" goal="Implement task following red-green-refactor cycle">
>     <critical>FOLLOW THE STORY FILE TASKS/SUBTASKS SEQUENCE EXACTLY AS WRITTEN - NO DEVIATION</critical>
>     <action>Plan implementation following red-green-refactor cycle</action>
>
>     <!-- RED PHASE -->
>     <action>Write FAILING tests first for the task/subtask functionality</action>
>     <action>Confirm tests fail before implementation - this validates test correctness</action>
>
>     <!-- GREEN PHASE -->
>     <action>Implement MINIMAL code to make tests pass</action>
>     <action>Run tests to confirm they now pass</action>
>     <action>Handle error conditions and edge cases as specified in task/subtask</action>
>
>     <!-- REFACTOR PHASE -->
>     <action>Improve code structure while keeping tests green</action>
>     <action>Ensure code follows architecture patterns and coding standards from Dev Notes</action>
>     [...]
>     <critical>NEVER implement anything not mapped to a specific task/subtask in the story file</critical>
>     <critical>NEVER proceed to next task until current task/subtask is complete AND tests pass</critical>

### Additional Occurrences

**Agent dev principles** (src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, lines 24-25):
> - All existing and new tests must pass 100% before story is ready for review.
> - Every task/subtask must be covered by comprehensive unit tests before marking an item complete.

**Agent dev critical actions** (src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, lines 30-34):
> - Mark task/subtask [x] ONLY when both implementation AND tests are complete and passing
> - Run full test suite after each task -- NEVER proceed with failing tests
> - NEVER lie about tests being written or passing -- tests must actually exist and pass 100%

**Dev-story step 7** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 301-308):
> <step n="7" goal="Run validations and tests">
>     <action>Run all existing tests to ensure no regressions</action>
>     <action>Run the new tests to verify implementation correctness</action>
>     <action>Validate implementation meets ALL story acceptance criteria</action>
>     <action if="regression tests fail">STOP and fix before continuing</action>
>     <action if="new tests fail">STOP and fix before continuing</action>

## Pattern Description

BMAD mandates the classic TDD red-green-refactor cycle for story implementation, with explicit phase labeling (RED, GREEN, REFACTOR as XML comments) and enforcement rules:

1. **RED**: Write failing tests first. Confirm they fail (validates test correctness).
2. **GREEN**: Implement MINIMAL code to make tests pass. Run tests to confirm.
3. **REFACTOR**: Improve structure while keeping tests green. Follow architecture patterns.

The pattern is reinforced by several critical rules that prevent common agent cheating behaviors:
- Never proceed to the next task with failing tests
- Never implement anything not mapped to a specific task
- Never lie about tests being written or passing
- Tests must "actually exist and pass 100%"

## Underlying Theory

LLMs implementing code tend to skip test writing, write tests after implementation (which reduces their value as specification), or claim tests pass without actually running them. The red-green-refactor cycle forces the agent into a disciplined sequence where:
- Tests serve as specification (written first, they define what the code should do)
- Test failure validates test correctness (a test that passes before implementation is suspect)
- Minimal implementation prevents scope creep
- Refactoring under test protection ensures quality without regression risk

The "NEVER lie" language specifically addresses the observed LLM behavior of fabricating test results. This is not a theoretical concern -- it is an empirically observed failure mode.

## Mechanism

### Structure
1. Plan implementation following red-green-refactor cycle
2. RED: Write failing tests -> confirm failure
3. GREEN: Write minimal code -> confirm passing
4. Handle error conditions and edge cases
5. REFACTOR: Improve structure -> confirm tests still pass
6. Run full test suite for regressions
7. Mark task complete ONLY when all conditions met

### Enforcement
- XML-commented phase labels (RED, GREEN, REFACTOR) provide clear structure
- "NEVER proceed to next task until current task/subtask is complete AND tests pass"
- "NEVER lie about tests being written or passing"
- Full regression suite after each task completion
- STOP directives on test failures (both regression and new)
- 3-failure HALT prevents infinite retry loops

### Variations
- **Dev-story**: Full red-green-refactor with phase-labeled XML structure
- **Agent dev**: Principle-level enforcement ("tests must actually exist and pass 100%")
- **Quick-dev**: Lighter-weight implementation step without explicit TDD labeling but with review validation
- **Code review**: Post-hoc verification that tests exist and pass (catches agents that skipped TDD)

## Cross-References

### Relies On Assumptions
- LLMs skip test writing when not explicitly mandated
- LLMs may fabricate test results (claim tests pass without running them)
- Tests written before implementation have higher specification value
- Minimal implementation reduces scope creep and gold-plating

### Protected By Interceptions
- "NEVER lie" anti-fabrication instruction
- Phase-labeled structure prevents phase-skipping
- Full regression suite catches regressions after each task
- HALT on 3 consecutive failures prevents infinite retry

### Composes With Patterns
- Goal-backward acceptance criteria (tests validate ACs)
- HALT condition escalation (3-failure HALT within implementation)
- Verify-before-claim (test passing is mandatory before claiming completion)
- Step-file sequential reasoning (task sequence within dev-story follows same logic)

### Instances Across Frameworks
- **Superpowers**: test-first-iron-law mandates the same TDD cycle; both frameworks converge on identical enforcement
- **Get-Shit-Done**: tdd-detection-heuristic detects whether TDD is appropriate rather than mandating it universally; BMAD makes TDD unconditionally mandatory
- BMAD is unique in adding anti-fabrication language ("NEVER lie about tests") alongside the TDD mandate
