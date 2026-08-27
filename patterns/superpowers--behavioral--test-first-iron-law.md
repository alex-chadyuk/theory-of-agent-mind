# Pattern: Test-First Iron Law

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: behavioral
- **Pattern Type**: test-first
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 33-45
- **Quote**:
> ## The Iron Law
>
> ```
> NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
> ```
>
> Write code before the test? Delete it. Start over.
>
> **No exceptions:**
> - Don't keep it as "reference"
> - Don't "adapt" it while writing tests
> - Don't look at it
> - Delete means delete
>
> Implement fresh from tests. Period.

### Additional Occurrences

**TDD universality** (skills/test-driven-development/SKILL.md, lines 18-22):
> **Always:**
> - New features
> - Bug fixes
> - Refactoring
> - Behavior changes

**Writing-plans task structure** (skills/writing-plans/SKILL.md, lines 65-103):
Every task in a plan follows TDD structure:
> - [ ] **Step 1: Write the failing test**
> - [ ] **Step 2: Run test to verify it fails**
> - [ ] **Step 3: Write minimal implementation**
> - [ ] **Step 4: Run test to verify it passes**
> - [ ] **Step 5: Commit**

**Debugging Phase 4** (skills/systematic-debugging/SKILL.md, lines 172-180):
> 1. **Create Failing Test Case**
>    - Simplest possible reproduction
>    - Automated test if possible
>    - MUST have before fixing
>    - Use the `superpowers:test-driven-development` skill for writing proper failing tests

**Writing-skills iron law** (skills/writing-skills/SKILL.md, lines 374-392):
> ## The Iron Law (Same as TDD)
>
> ```
> NO SKILL WITHOUT A FAILING TEST FIRST
> ```
>
> This applies to NEW skills AND EDITS to existing skills.
>
> Write skill before testing? Delete it. Start over.
> Edit skill without testing? Same violation.
>
> **No exceptions:**
> - Not for "simple additions"
> - Not for "just adding a section"
> - Not for "documentation updates"
> - Don't keep untested changes as "reference"

**SDD subagent TDD requirement** (skills/subagent-driven-development/SKILL.md, lines 273-274):
> **Subagents should use:**
> - **superpowers:test-driven-development** - Subagents follow TDD for each task

**Implementer self-review** (skills/subagent-driven-development/implementer-prompt.md, lines 93-96):
> **Testing:**
> - Do tests actually verify behavior (not just mock behavior)?
> - Did I follow TDD if required?
> - Are tests comprehensive?

**Verification-before-completion red-green cycle** (skills/verification-before-completion/SKILL.md, lines 86-89):
> **Regression tests (TDD Red-Green):**
> ```
> Write -> Run (pass) -> Revert fix -> Run (MUST FAIL) -> Restore -> Run (pass)
> ```

## Pattern Description

Test-Driven Development is the framework's single most pervasive behavioral pattern. It is not merely recommended -- it is called "The Iron Law" and enforced with absolute language, extended rationalization defenses, and a nuclear enforcement mechanism (delete all code written without tests).

The pattern operates at three levels:
1. **Code**: Every new function, bug fix, and behavior change must have a failing test before implementation code exists.
2. **Plans**: Every task in an implementation plan is structured as a TDD cycle (write test -> verify fails -> implement -> verify passes -> commit).
3. **Skills**: Skill creation itself follows TDD -- pressure scenarios (tests) must fail before the skill (implementation) is written.

The "delete and restart" enforcement is notable: if code is written before its test, the code must be deleted entirely. Not kept as reference, not adapted, not even looked at. This is the framework's most extreme behavioral mandate.

## Underlying Theory

The framework articulates its theory explicitly in a 48-line section (lines 207-255):

1. **Tests written after code prove nothing**: They pass immediately, so you never know if they test the right thing. "Tests-after answer 'What does this do?' Tests-first answer 'What should this do?'"
2. **Tests-after are biased**: "You test what you built, not what's required. You verify remembered edge cases, not discovered ones."
3. **The sunk cost of writing code first is real**: But keeping unverified code is technical debt. "Working code without real tests is technical debt."
4. **TDD is pragmatic, not dogmatic**: "Finds bugs before commit, prevents regressions, documents behavior, enables refactoring."

The extension to skill creation (writing-skills) reveals a deeper principle: TDD is not just a coding technique but a general epistemological pattern. You cannot know if something works unless you first defined what "works" means and demonstrated that the current state does NOT meet that definition.

Without TDD, agents produce code that appears to work but has untested edge cases, regression vulnerabilities, and implementation-biased tests that verify the code rather than the requirements.

## Mechanism

### Structure
The Red-Green-Refactor cycle:
1. **RED**: Write one failing test (one behavior, clear name, real code)
2. **Verify RED**: Run test, confirm it fails for the expected reason (feature missing, not typo)
3. **GREEN**: Write the simplest code that passes the test
4. **Verify GREEN**: Run test, confirm it passes, confirm no other tests broke
5. **REFACTOR**: Clean up (remove duplication, improve names), keep tests green
6. **Repeat**: Next failing test for next behavior

### Enforcement
- The Iron Law (absolute, stated as code block for visual prominence)
- Delete-and-restart mandate (nuclear option for violations)
- 11-row rationalization table (covering "too simple to test", "I'll test after", "tests after achieve same goals", etc.)
- 13-item red flags list
- 48-line extended rebuttal section for the 5 most common excuses
- Verification checklist with 8 items, ending with "Can't check all boxes? You skipped TDD. Start over."
- Plan structure mandates TDD format for every task
- Writing-skills extends the same enforcement to non-code artifacts

### Variations
- **Standard TDD**: Full red-green-refactor for production code
- **Plan TDD**: Each plan task is pre-formatted as TDD steps
- **Debug TDD**: Bug fixes require a failing test reproducing the bug before the fix
- **Skill TDD**: Skill creation uses pressure scenarios as "tests" and skill documents as "implementation"
- **Regression TDD**: After a fix, revert the fix to confirm the test catches the regression

The skill TDD variation is the most creative adaptation. It recognizes that the principle "define failure before implementing the fix" applies to documentation and process design, not just code.

## Cross-References

### Relies On Assumptions
- LLMs will skip testing when not mandated
- Tests written after code are biased toward the implementation
- Failing tests are the only reliable proof that a test tests something
- LLMs can follow the TDD cycle when it is made explicit and enforced

### Protected By Interceptions
- Anti-rationalization defense (11 rationalizations enumerated and countered)
- Red flags list (13 thought patterns that indicate TDD violation)
- "Violating the letter of the rules is violating the spirit of the rules" (preemptive meta-defense)

### Composes With Patterns
- Delete-and-restart (enforcement mechanism for TDD violations)
- Verify-before-claim (TDD verify steps are instances of this pattern)
- Decomposition into phases (TDD decomposes implementation into red-green-refactor phases)
- Self-hosting meta-pattern (TDD is applied to skill creation itself)
- Pipeline with hard gates (plan tasks gate on TDD completion)

### Instances Across Frameworks
None analyzed yet.
