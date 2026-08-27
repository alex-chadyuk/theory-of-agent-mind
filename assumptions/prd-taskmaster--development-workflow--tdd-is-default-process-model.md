# Assumption: Test-Driven Development Is the Default Process Model for All Work

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/CLAUDE.md.template
- **Lines**: 52-95
- **Quote**:
> ## Development Workflow: TDD-First Approach
> ### MANDATORY: Test-Driven Development
> **Every feature, every task, every change follows TDD:**
> ```
> RED → GREEN → REFACTOR
> ```
> 1. **RED** - Write a failing test that defines desired behavior
> 2. **GREEN** - Implement minimal code to make the test pass
> 3. **REFACTOR** - Improve code quality while keeping tests green

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 633 — "**Remember:** Test first, implement second, validate always. TDD is not optional - it's how we ensure quality and maintain velocity over time."
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 326-332 — "Continuous Validation: 1. Before implementation - Write tests (red) / 2. During implementation - Run tests frequently / 3. After implementation - All tests pass (green) / 4. Before task completion - Blind-validator agent / 5. Before commit - Full test suite passes".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 117-124 — "Task Workflow: 1. Read the task / 2. Read the PRD / 3. Write tests / 4. Implement / 5. Validate / 6. Mark complete".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 581-589 — "Always Do: ✅ Write tests before implementation (TDD)".

## The Assumption

PRD-Taskmaster assumes Test-Driven Development is the right process model for every kind of work the host project does — every feature, every task, every change. The framework injects a TDD-mandatory `CLAUDE.md` into the host project as a one-shot context-injection at Step 10.5 and expects future sessions to read that file and follow the RED → GREEN → REFACTOR cycle. There is no carve-out for refactor-only tasks, doc changes, config tweaks, prototype work, or research spikes.

## Why This Is an Assumption

TDD is not universally accepted. Many engineering communities run effective non-TDD workflows (test-after, exploratory coding, type-driven development, formal verification, REPL-driven coding). Even within TDD advocates, there's significant debate about when tests precede implementation vs follow it. PRD-Taskmaster commits to TDD as a NON-NEGOTIABLE norm and uses heavy compliance language ("MANDATORY", "Never Skip Tests", "TDD is not optional") to enforce it. A framework with a different assumption would either treat tests as one of several valid quality strategies or only require tests at integration boundaries.

## Implications

- The CLAUDE.md.template installed into the host project carries TDD enforcement language into every future agent session — beyond the lifetime of the skill invocation itself.
- The "Tests are 95% of planning" recursive slogan implies that even within "implementation mechanics", planning (test-writing) dominates execution (implementation).
- The TDD requirement combines with `blind-validator` gate to form a 2-of-2 quality criterion: tests must exist AND pass AND blind-validator must pass before completion.
- Tasks that lack acceptance criteria (e.g., research spikes) are not first-class citizens — the framework would force them into a TDD shape or block completion.
- The TDD Cycle In Practice example (CLAUDE.md.template:67-86) uses fictional `write_test()` / `implement_feature()` / `refactor_code()` — pseudocode, not real test commands — implying the framework expects the real-test-runner setup to be defined in `{{TEST_COMMAND}}` (line 567).

## Dependencies and Conflicts

### Depends On
- The host project has an existing test runner and convention.
- All work types (feature / fix / refactor / docs / config) can be expressed as test-first.
- The agent will continue to read CLAUDE.md across sessions and treat its content as binding.
- TDD provides better outcomes than test-after for THIS kind of work.

### Conflicts With
- Frameworks that allow non-TDD workflows.
- Research / exploration phases where tests precede understanding.
- Formal-methods or type-driven approaches where tests are not the primary verification.

### Related Patterns
- TDD cycle (RED → GREEN → REFACTOR → VALIDATE) as `behavioral/test-first`.
- Multi-layer validation (tests + blind-validator + USER-TEST) as `organizational/review-gate`.
- CLAUDE.md injection as `organizational/context-injection`.

### Related Interceptions
- "→ STOP" stop-words against test-skipping rationalizations (CLAUDE.md.template:88-95).
- "Never Do: Skip tests to 'move faster'" behavioral-guardrail.
- "Mark task complete without validation" prohibition.

### Theory Linkage
- **quality-theory** (process-correct, very heavily): the framework defines quality almost entirely by process compliance — tests-first being the dominant process.
- **compliance-theory** (persuasion-based + structure-based hybrid): "MANDATORY" emphasis is persuasion; CLAUDE.md injection is a structural compliance mechanism.
