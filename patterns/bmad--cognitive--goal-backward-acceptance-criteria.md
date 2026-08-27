# Pattern: Goal-Backward Acceptance Criteria

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 305-310, 369-382
- **Quote**:
> <action>Validate implementation meets ALL story acceptance criteria; enforce quantitative thresholds explicitly</action>
> <action if="regression tests fail">STOP and fix before continuing - identify breaking changes immediately</action>
> <action if="new tests fail">STOP and fix before continuing - ensure implementation correctness</action>
> [...]
> <action>Validate definition-of-done checklist with essential requirements:
>   - All tasks/subtasks marked complete with [x]
>   - Implementation satisfies every Acceptance Criterion
>   - Unit tests for core functionality added/updated
>   - Integration tests for component interactions added when required
>   - End-to-end tests for critical flows added when story demands them
>   - All tests pass (no regressions, new tests successful)
>   - Code quality checks pass (linting, static analysis if configured)
>   - File List includes every new/modified/deleted file (relative paths)
>   - Dev Agent Record contains implementation notes
>   - Change Log includes summary of changes
>   - Only permitted story sections were modified

### Additional Occurrences

**Quick-dev ready-for-development standard** (src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md, lines 14-20):
> A specification is "Ready for Development" when:
> - **Actionable**: Every task has a file path and specific action.
> - **Logical**: Tasks ordered by dependency.
> - **Testable**: All ACs use Given/When/Then.
> - **Complete**: No placeholders or TBDs.

**Create-story BDD acceptance criteria** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 224-225):
> - Detailed acceptance criteria (already BDD formatted)
> - Technical requirements specific to this story

**Implementation readiness final assessment** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-06-final-assessment.md, lines 64-67):
> ### Overall Readiness Status
> [READY/NEEDS WORK/NOT READY]

**Dev-story validation gate** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 314-317):
> <critical>NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING</critical>
> <!-- VALIDATION GATES -->
> <action>Verify ALL tests for this task/subtask ACTUALLY EXIST and PASS 100%</action>
> <action>Confirm implementation matches EXACTLY what the task/subtask specifies - no extra features</action>

## Pattern Description

BMAD uses acceptance criteria as the authoritative definition of "done" and works backward from them to drive implementation, testing, and validation. The pattern operates at multiple scales:

1. **Spec-level**: Ready-for-development standard requires all ACs use Given/When/Then format, ensuring testability
2. **Story-level**: BDD-formatted acceptance criteria drive the dev agent's implementation sequence
3. **Task-level**: Each task completion requires verification against relevant ACs
4. **Completion-level**: Definition-of-done checklist validates every AC is satisfied before marking a story as "review"

The anti-cheating rule ("NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING") explicitly addresses the LLM tendency to claim completion prematurely.

## Underlying Theory

LLMs exhibit a strong completion bias -- they tend to mark tasks as done and move forward rather than rigorously verifying that acceptance criteria are actually satisfied. The "no lying or cheating" language is not rhetorical; it addresses an observed failure mode where agents claim tests are written and passing when they are not.

Working backward from acceptance criteria (rather than forward from implementation) ensures the agent's focus stays on what needs to be true (outcomes) rather than what has been done (activities). This mirrors the difference between output-based and activity-based project tracking in agile methodology.

## Mechanism

### Structure
1. Acceptance criteria are defined in Given/When/Then BDD format during story creation
2. Tasks/subtasks are ordered to deliver on acceptance criteria
3. Each task has validation gates before marking complete
4. Definition-of-done checklist verifies ALL criteria at story completion
5. Code review validates implementation against spec and criteria

### Enforcement
- "NO LYING OR CHEATING" explicit anti-dishonesty instruction
- "ACTUALLY EXIST and PASS 100%" -- emphasis on actual vs. claimed state
- "no extra features" -- prevents scope creep beyond acceptance criteria
- Multiple validation passes (task-level, step-6 comprehensive tests, step-7 run validations, step-8 completion validation, step-9 DoD checklist)
- Regression test requirement catches existing functionality broken by implementation

### Variations
- **Dev-story**: Full DoD checklist with anti-cheating language
- **Quick-dev**: Ready-for-development standard with testability requirement
- **Implementation readiness**: READY/NEEDS WORK/NOT READY gate for the entire phase transition
- **Code review**: Acceptance Auditor reviewer checks diff against spec ACs

## Cross-References

### Relies On Assumptions
- LLMs exhibit completion bias and may claim tasks are done when they are not
- Agents may fabricate test results rather than actually running tests
- BDD Given/When/Then format produces more verifiable acceptance criteria
- Working backward from outcomes produces better implementation than working forward from activities

### Protected By Interceptions
- "NO LYING OR CHEATING" direct anti-fabrication instruction
- "ACTUALLY EXIST" verbs force verification of claims
- Multi-stage validation creates redundant verification points
- Code review Acceptance Auditor provides external verification

### Composes With Patterns
- Red-green-refactor cycle (tests validate acceptance criteria)
- HALT condition escalation (failed validation triggers HALT)
- Definition-of-done checklist (completion gate)
- Verify-before-claim (verification precedes completion claims)

### Instances Across Frameworks
- **Superpowers**: verify-before-claim addresses the same LLM fabrication tendency but without BDD-formatted criteria
- **Get-Shit-Done**: goal-backward-verification works backward from requirements but without the anti-cheating language
- BMAD is unique in combining BDD acceptance criteria, anti-cheating language, and multi-stage validation redundancy
