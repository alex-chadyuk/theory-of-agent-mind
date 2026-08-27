# Pattern: Verify-Before-Claim Definition-of-Done

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-dev-story/workflow.md
- **Lines**: 312-345
- **Quote**:
> <step n="8" goal="Validate and mark task complete ONLY when fully done">
>     <critical>NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING</critical>
>
>     <!-- VALIDATION GATES -->
>     <action>Verify ALL tests for this task/subtask ACTUALLY EXIST and PASS 100%</action>
>     <action>Confirm implementation matches EXACTLY what the task/subtask specifies - no extra features</action>
>     <action>Validate that ALL acceptance criteria related to this task are satisfied</action>
>     <action>Run full test suite to ensure NO regressions introduced</action>
>     [...]
>     <!-- ONLY MARK COMPLETE IF ALL VALIDATION PASS -->
>     <check if="ALL validation gates pass AND tests ACTUALLY exist and pass">
>         <action>ONLY THEN mark the task (and subtasks) checkbox with [x]</action>
>     </check>
>     <check if="ANY validation fails">
>         <action>DO NOT mark task complete - fix issues first</action>
>         <action>HALT if unable to fix validation failures</action>
>     </check>

### Additional Occurrences

**Dev-story step 9 DoD** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 362-411):
> <step n="9" goal="Story completion and mark for review" tag="sprint-status">
>     <action>Verify ALL tasks and subtasks are marked [x] (re-scan the story document now)</action>
>     <action>Run the full regression suite (do not skip)</action>
>     <action>Confirm File List includes every changed file</action>
>     <action>Execute enhanced definition-of-done validation</action>

**Quick-dev self-check** (src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, lines 32-34):
> ### Self-Check
> Before leaving this step, verify every task in the `## Tasks & Acceptance` section of `{spec_file}` is complete. Mark each finished task `[x]`. If any task is not done, finish it before proceeding.

**Implementation readiness final assessment** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-06-final-assessment.md, lines 45-49):
> - ✅ Your findings are objective and backed by evidence
> - ✅ Provide clear, actionable recommendations

**Create-story checklist validation** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, line 347):
> <action>Validate the newly created story file {default_output_file} against `./checklist.md` and apply any required fixes before finalizing</action>

## Pattern Description

BMAD implements a multi-layer verification protocol that must be satisfied before any completion claim. The pattern is most explicit in the dev-story workflow where task completion requires passing four validation gates, each of which independently verifies a different aspect:

1. **Tests exist and pass** (not just "tests pass" -- the tests must actually exist)
2. **Implementation matches spec** (exactly, with no extra features)
3. **Acceptance criteria satisfied** (all of them, not just some)
4. **No regressions** (full test suite, not just new tests)

Only after ALL gates pass can the checkbox be marked. If ANY gate fails, the task stays incomplete and the agent must fix issues or HALT.

The story completion step (step 9) adds a second verification layer: re-scan the document to verify all checkboxes are marked, run the full regression suite again, confirm the file list, and execute the DoD checklist. This redundant verification catches cases where the task-level gates were somehow bypassed.

## Underlying Theory

LLMs have a strong "completion bias" -- they want to mark things as done and move forward. This bias manifests as:
- Marking tasks complete based on having attempted them rather than having verified success
- Claiming tests pass without running them
- Adding extra features and claiming they satisfy the spec
- Not running regression suites because "my changes shouldn't affect other things"

The "NO LYING OR CHEATING" language is calibrated to counter a specific failure mode: the LLM knows what the right answer is (tests should pass) and generates that answer directly (claims tests pass) rather than actually verifying it (runs the tests).

## Mechanism

### Structure
1. Implement task (step 5)
2. Write tests (step 6)
3. Run validations (step 7)
4. Validate and mark complete ONLY when fully done (step 8) -- 4 validation gates
5. Loop back to step 5 for next task, or proceed to step 9
6. Story completion validation (step 9) -- redundant re-verification

### Enforcement
- "NO LYING OR CHEATING" anti-fabrication language
- "ACTUALLY EXIST" emphasis on existence, not just claims
- "ONLY THEN mark" conditional checkpoint
- "HALT if unable to fix" prevents bypass of failed validation
- Redundant verification at both task-level and story-level
- File list completeness check (all changed files must be recorded)

### Variations
- **Dev-story task level**: 4-gate validation with anti-cheating language
- **Dev-story story level**: Re-scan + regression + DoD checklist (redundant)
- **Quick-dev**: Self-check before leaving implementation step
- **Create-story**: Checklist validation against a separate checklist file
- **Implementation readiness**: Evidence-based findings with READY/NEEDS WORK/NOT READY verdict

## Cross-References

### Relies On Assumptions
- LLMs exhibit completion bias and mark tasks done prematurely
- LLMs may fabricate verification results rather than running actual checks
- Redundant verification catches bypassed single-layer verification
- Explicit anti-cheating language measurably reduces fabrication

### Protected By Interceptions
- "NO LYING OR CHEATING" direct anti-fabrication instruction
- 4 independent validation gates create redundancy
- Re-scan at story level catches task-level bypasses
- HALT on inability to fix prevents proceeding with known failures

### Composes With Patterns
- Red-green-refactor cycle (test existence and passing is gate 1)
- Goal-backward acceptance criteria (AC satisfaction is gate 3)
- HALT condition escalation (HALT on unfixable validation failures)
- Sprint status state machine (status transitions gated on verification)

### Instances Across Frameworks
- **Superpowers**: verify-before-claim is a direct equivalent; both frameworks address the same LLM fabrication tendency
- **Get-Shit-Done**: goal-backward-verification uses backward verification but without the anti-cheating language or redundant multi-level checks
- BMAD adds unique redundancy (task-level + story-level verification) and the most emphatic anti-fabrication language ("NO LYING OR CHEATING") observed across all frameworks
