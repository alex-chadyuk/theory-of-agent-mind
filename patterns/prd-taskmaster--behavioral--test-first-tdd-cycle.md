# Pattern: Test-First TDD Cycle (RED → GREEN → REFACTOR → VALIDATE)

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: test-first
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 52–95
- **Quote**:
> ## Development Workflow: TDD-First Approach
>
> ### MANDATORY: Test-Driven Development
>
> **Every feature, every task, every change follows TDD:**
>
> ```
> RED → GREEN → REFACTOR
> ```
>
> 1. **RED** - Write a failing test that defines desired behavior
> 2. **GREEN** - Implement minimal code to make the test pass
> 3. **REFACTOR** - Improve code quality while keeping tests green
>
> [...]
>
> ### Never Skip Tests
>
> **IMPORTANT:** Do NOT implement features without tests. If you catch yourself:
> - Writing implementation code before tests → STOP
> - Skipping tests "to move faster" → STOP
> - Planning to "add tests later" → STOP
>
> **Always write tests first.**

### Additional Occurrences
- `prd-taskmaster/templates/CLAUDE.md.template:14–16` — slogan: "Planning is 95% of the work. Tests are 95% of planning. Write tests first, implement second, validate always."
- `prd-taskmaster/templates/CLAUDE.md.template:77–86` — explicit 4-stage cycle (RED → GREEN → REFACTOR → VALIDATE) where the 4th step invokes the blind-validator agent.
- `prd-taskmaster/templates/CLAUDE.md.template:148–159` — "Only mark complete when... All tests pass... Blind-Validator agent confirms compliance".
- `prd-taskmaster/templates/CLAUDE.md.template:325–333` — "Continuous Validation": tests checkpoint at every step (before, during, after, before-completion, before-commit).
- `prd-taskmaster/templates/CLAUDE.md.template:580–589` — "Always Do" list opens with "Write tests before implementation (TDD)".
- `prd-taskmaster/templates/CLAUDE.md.template:591–600` — "Never Do" list opens with "Skip tests to 'move faster'", "Implement before writing tests", "Mark task complete without validation".

## Pattern Description

The framework's downstream execution discipline is governed by a **four-phase test-first cycle**: RED (write failing test) → GREEN (minimal implementation) → REFACTOR (improve while green) → VALIDATE (blind-validator confirms PRD compliance). Every task — every subtask — flows through this cycle.

The "MANDATORY" framing is unusually strong even for TDD-prescriptive frameworks. The pattern is defended by *thought-interception language*: the agent is told to monitor its own intent ("If you catch yourself: writing implementation code before tests → STOP") and act on internal triggers, not just external rules. This is rare in TDD enforcement; most frameworks prescribe the steps without prescribing self-monitoring.

The fourth phase (VALIDATE) is what differentiates PRD-Taskmaster's cycle from canonical Beck-style TDD: instead of declaring "green" sufficient, the framework requires a *separate agent* (blind-validator) to confirm the implementation matches the PRD's acceptance criteria *without seeing the implementation code*. This closes the goal-backward loop — tests can pass while still missing the PRD's intent; blind validation catches that gap.

The pattern is documented in the `CLAUDE.md.template` that the skill writes into the host project at Step 10.5. Once written, it governs the host agent's behavior for every task — but the skill itself cannot enforce it after handoff (the host agent reads CLAUDE.md as advice, not as a runtime guardrail).

## Underlying Theory

The framework's belief is layered:

1. **Without tests, "done" is undefined.** Implementation-first work produces ambiguous completion criteria (the agent declares done when the code looks finished, not when behavior matches the spec).
2. **LLMs systematically prefer implementation over tests.** Implementation feels productive; tests feel like overhead. The framework treats this as a *psychological* failure mode and intercepts it at the thought level ("if you catch yourself..."), not just behaviorally.
3. **Even passing tests can miss the PRD.** The tests the agent writes reflect the agent's interpretation of the requirements. Blind validation reads the *PRD itself* and tests the *running implementation*, providing an external check.

The slogan ("Tests are 95% of planning") is a rhetorical inversion of the framework's main slogan ("Planning is 95% of the work") — tests are the operational form of plans. This makes the TDD cycle the runtime instantiation of the upstream PRD-discipline pattern.

The `MANDATORY` + `STOP` + `Never Skip` language reflects compliance-via-persuasion: the framework knows it cannot structurally prevent the host agent from skipping tests, so it engineers compliance via emphatic prohibition. The codified `SKILL.md` (v3.0) drops most persuasion language for the framework's own steps but preserves it intact in `CLAUDE.md.template`, because the host agent runs outside the skill's control.

## Mechanism

### Structure
For each task:
1. **Read task** — understand requirements, acceptance criteria, dependencies (CLAUDE.md.template:117–124).
2. **Read PRD** — reference relevant PRD sections.
3. **RED** — write failing test based on acceptance criteria.
4. **GREEN** — implement minimal code to pass.
5. **REFACTOR** — clean up while green.
6. **VALIDATE** — `/blind-validator .taskmaster/docs/prd.md` — agent reads PRD and tests implementation without code visibility.
7. **Mark complete** — only after blind-validator passes.
8. **Commit** — only tested code (`CLAUDE.md.template:440`).

### Enforcement
- **Prompt-level**: "MANDATORY", "STOP", "Never", "Always" — the heaviest persuasion language in the framework.
- **Thought-interception**: "If you catch yourself: writing implementation code before tests → STOP" is a rare instance of self-monitoring instructions in this framework.
- **Structural at completion**: "Only mark complete when... All tests pass... Blind-Validator agent confirms" — completion gating.
- **Quality checklist**: 9-item check (CLAUDE.md.template:336–346) repeats the gate at task level.
- **Always-Do / Never-Do lists**: redundant reinforcement at the document's end.
- **No structural enforcement after handoff**: the skill cannot run the test command itself; it relies on the host agent's reading of CLAUDE.md.

### Variations
- **Validate phase optional in template's literal cycle text** (lines 56–60: only RED → GREEN → REFACTOR shown; the 4-phase variant appears at lines 77–86 in the worked example). The framework names both, with VALIDATE as the operational completion gate.
- **Per-subtask vs per-task**: TDD cycle described at task level but composes with subtask-level branches (each subtask's commit also requires tests passing).
- **Full Autonomous mode**: explicitly skips USER-TEST tasks but the framework does *not* explicitly relax TDD; the implication is that automated tests still gate completion.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--tdd-applicable-everywhere` (expected): TDD is applicable to every task type (UI, backend, infra). The framework offers no escape hatch.
- `prd-taskmaster--agent-capability--blind-validator-exists` (expected): blind-validator agent is provided by the host harness.
- `prd-taskmaster--llm-behavior--obeys-mandatory-language` (expected): the host agent honors MANDATORY/STOP/Never directives.
- `prd-taskmaster--user-interaction--user-trusts-agent-output` (expected): the explicit instruction "Trust agent output - agents are specialized, their results are reliable" (CLAUDE.md.template:254) — the framework outsources validation to agents on this assumption.

### Protected By Interceptions
- Thought-interception "If you catch yourself..." (lines 90–94) — primary defense against TDD shortcut reasoning.
- "Mark task complete without validation" — listed in Never-Do (line 595), a behavioral-guardrail interception.
- Quality checklist (lines 338–346) — attention-director interception forcing per-task review.

### Composes With Patterns
- `prd-taskmaster--cognitive--goal-backward-smart-metrics` — the SMART acceptance criteria *are* the test-first targets.
- `prd-taskmaster--behavioral--verify-before-claim-blind-validator` — VALIDATE phase is the verify-before-claim instance at task completion.
- `prd-taskmaster--behavioral--commit-discipline-branch-per-task` — TDD cycle composes with the git policy: each phase ends in a commit.
- `prd-taskmaster--organizational--review-gate-blind-validator` — VALIDATE is the runtime gate.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--red-green-refactor-cycle` — direct sibling. PRD-Taskmaster adds the VALIDATE phase via blind-validator.
- **OpenSpec**: tasks-checkbox-discipline checks but does not enforce TDD; the order of write-test-then-implement is not load-bearing in OpenSpec.
- **Spec Kit**: testing emphasis but no formal TDD cycle.
- **Claude Code**: no formal TDD; built on tool-use rather than test-first.

### Theory Linkage
Implements a **quality-theory** position toward `outcome-correct` (tests are the predicate; passing them is "done"), with a strong overlay of `process-correct` (the cycle ordering matters: tests *before* implementation, not after).

Implements a **compliance-theory** position toward `persuasion-based` for the host-agent layer (MANDATORY/STOP language) — reflecting that the skill cannot structurally enforce TDD on the host agent. This is a deliberate compliance-strategy split: the skill's own steps use structural compliance (script.py mediation), but the post-handoff workflow (governed by CLAUDE.md.template) uses persuasion-based compliance.

## Economic Attributes
- **Cost Tier**: high — TDD doubles per-feature work (write test, then implement) plus blind-validator agent invocation.
- **When to Skip**: never; the framework lists no escape hatch. The implicit relaxation is that Full Autonomous mode skips USER-TEST checkpoints but not TDD itself.
- **Tradeoff**: substantial per-feature overhead in exchange for goal-backward guarantees and reduced post-implementation rework.
