# Assumption: Test-Driven Development Is the Universal Correct Methodology for All Code

## Metadata
- **Framework**: superpowers
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 31-37
- **Quote**:
> ## The Iron Law
>
> ```
> NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
> ```
>
> Write code before the test? Delete it. Start over.

### Supporting Evidence
- **File**: skills/test-driven-development/SKILL.md, lines 17-28 — TDD applies to every category of work: "**Always:** New features, Bug fixes, Refactoring, Behavior changes. **Exceptions (ask your human partner):** Throwaway prototypes, Generated code, Configuration files."
- **File**: skills/test-driven-development/SKILL.md, lines 38-44 — Deletion is absolute: "**No exceptions:** Don't keep it as 'reference'. Don't 'adapt' it while writing tests. Don't look at it. Delete means delete."
- **File**: skills/test-driven-development/SKILL.md, lines 365-371 — Final rule repeated: "Production code → test exists and failed first. Otherwise → not TDD. No exceptions without your human partner's permission."
- **File**: skills/writing-skills/SKILL.md, lines 8-11 — TDD extended to documentation: "**Writing skills IS Test-Driven Development applied to process documentation.** You write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes)."
- **File**: skills/writing-skills/SKILL.md, lines 374-378 — Same Iron Law for skills: "NO SKILL WITHOUT A FAILING TEST FIRST. This applies to NEW skills AND EDITS to existing skills. Write skill before testing? Delete it. Start over."
- **File**: skills/writing-plans/SKILL.md, lines 38-44 — Plans are structured around TDD: "**Each step is one action (2-5 minutes):** 'Write the failing test' - step. 'Run it to make sure it fails' - step. 'Implement the minimal code to make the test pass' - step."
- **File**: skills/systematic-debugging/SKILL.md, lines 175-179 — Debugging integrates TDD: "**Create Failing Test Case** - Simplest possible reproduction - Automated test if possible - MUST have before fixing - Use the `superpowers:test-driven-development` skill for writing proper failing tests"

## The Assumption

The framework assumes that Test-Driven Development — specifically the strict red-green-refactor cycle where tests are written before implementation and failing tests are verified before code is written — is the correct methodology for essentially all software development work performed by agents. This is not presented as one methodology among several but as an "Iron Law" with no exceptions except by explicit user permission. The assumption extends beyond code: TDD is also the prescribed methodology for writing skills (documentation), where "pressure scenarios" serve as tests and "baseline agent behavior" serves as the failing test.

## Why This Is an Assumption

TDD is a specific methodology with known tradeoffs, not a universal law of software engineering. Legitimate alternatives include: exploratory programming (build to understand the problem, then test), property-based testing (specify invariants rather than specific test cases), formal verification (prove correctness mathematically), manual testing for UI/UX work, and acceptance testing (test at integration boundaries rather than unit level). Many successful software projects use test-after or mixed approaches. The framework's "delete and start over" rule assumes TDD produces better code than any alternative, including writing code first and then adding tests — an empirically contested claim. The extension to documentation ("TDD for skills") treats a code methodology as a universal epistemological principle.

## Implications

TDD as universal methodology shapes every execution path in the framework. Plans are structured as TDD cycles with explicit "write failing test / verify failure / write code / verify pass" steps. The SDD implementer prompt instructs subagents to "Write tests (following TDD if task says to)." Debugging requires a failing test before any fix. The framework provides no guidance for work that doesn't fit the TDD model (UI prototyping, data migration scripts, infrastructure configuration). The "delete and start over" rule means any accidental deviation from TDD requires discarding potentially correct work, which assumes the process guarantee (test-first) is more valuable than the work product (functioning code).

## Dependencies and Conflicts

### Depends On
- Test infrastructure exists or can be created for the project
- The work is testable at the unit/integration level
- Agent can write meaningful tests (not just mock-heavy stubs)
- The overhead of TDD is justified by the quality improvement for agent-written code

### Conflicts With
- Exploratory development approaches
- Rapid prototyping workflows
- Projects without test infrastructure
- Work that is inherently difficult to test (UI aesthetics, performance characteristics, concurrent systems)

### Related Patterns
- Test-first (behavioral pattern: verification before or alongside implementation)
- Red-green-refactor (cognitive pattern: enforced sequential reasoning)
- Incremental delivery (small, validated steps)

### Related Interceptions
- "Thinking 'skip TDD just this once'? Stop. That's rationalization." — direct thought interception
- 13 enumerated red flags that trigger "Delete code. Start over with TDD."
- "Violating the letter of the rules is violating the spirit of the rules." — meta-rationalization pre-emption
