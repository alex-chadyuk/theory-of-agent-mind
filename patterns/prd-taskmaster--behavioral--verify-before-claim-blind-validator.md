# Pattern: Verify-Before-Claim via Blind-Validator

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 148–159
- **Quote**:
> ### Marking Tasks Complete
>
> **Only mark complete when:**
> - ✅ All tests pass
> - ✅ Blind-validator agent confirms compliance with PRD
> - ✅ Acceptance criteria met
> - ✅ Code is refactored and clean
> - ✅ Documentation updated (if required)

### Additional Occurrences
- `prd-taskmaster/templates/CLAUDE.md.template:181–199` — full blind-validator description: "Validate implementation against PRD without seeing code... 1. Read the PRD requirements; 2. Test the implementation (without reading code); 3. Verify acceptance criteria; 4. Report pass/fail with details".
- `prd-taskmaster/templates/CLAUDE.md.template:348–370` — "Using Blind-Validator" section emphasizes the no-code-visibility property: "Validate against requirements WITHOUT seeing implementation details... Prevents implementation bias... Catches requirement gaps."
- `prd-taskmaster/templates/CLAUDE.md.template:370` — "Only mark task complete after blind-validator passes."
- `prd-taskmaster/templates/CLAUDE.md.template:539–544` — daily workflow's step 7 ("VALIDATE") and step 8 ("Mark complete (only if validation passes)") mark the operational sequence.
- `prd-taskmaster/SKILL.md:152–164` — Step 7 (validate-prd) is the *upstream* analogue: validate the PRD before claiming it's good. Same pattern at a different level.

## Pattern Description

The agent is forbidden from claiming task completion based on its own assessment. Completion requires an **external verification step** by a separate agent (`blind-validator`) that:

1. **Reads the PRD requirements** — the goal-backward source of truth.
2. **Tests the running implementation** — observes behavior, not code.
3. **Cannot see the implementation code** — the "blind" property.
4. **Reports pass/fail per acceptance criterion** — structured output, not narrative confidence.

The blindness property is load-bearing: it isolates the verifier from implementation-bias (the temptation to declare "this code looks right, therefore it works"). Verification by a coder always risks seeing intent in the code; verification by an isolated agent forces the spec to be the ground truth.

The pattern repeats at the upstream level: at Step 7 of the skill pipeline, the PRD itself is verified by `script.py validate-prd` (a deterministic 13-check rubric) before being claimed as ready. That's verify-before-claim for the artifact; blind-validator is verify-before-claim for the implementation.

The completion criteria are explicitly enumerated as a 5-item checklist (`CLAUDE.md.template:148–159`); the agent must satisfy all five. "All tests pass" alone is *insufficient* — blind-validator's confirmation is a separate gate.

## Underlying Theory

The framework's belief is that LLMs systematically over-claim completion. The agent that wrote the implementation is the worst possible verifier: it carries an interpretive frame that makes its own work look right. Even passing tests can be misleading when the test was written by the same agent that wrote the implementation — both can share the same misreading of the PRD.

Blind validation engineers a *fresh interpretive frame*. The validator agent reads the PRD without prior context, runs the implementation as a black box, and reports against the PRD's structured criteria. This isolates verification from generation in the same way that human code review tries to (but with the additional structural guarantee that the validator literally cannot see the code).

The "without seeing code" constraint also blocks the failure mode where the validator becomes a co-conspirator: if the validator could read the implementation, it could rationalize observed behavior into PRD-compliance. By denying it the implementation, the framework forces it to test from outside.

The 5-item completion checklist reflects a related belief: testing alone, validation alone, refactoring alone — none is sufficient. A composite gate is needed because each individual gate has known false-positive failure modes.

## Mechanism

### Structure
1. Agent completes implementation (after RED → GREEN → REFACTOR).
2. Agent invokes `/blind-validator .taskmaster/docs/prd.md`.
3. Validator reads the PRD requirements and acceptance criteria.
4. Validator runs/tests the implementation as a black box.
5. Validator reports pass/fail per criterion.
6. Agent checks the 5-item completion checklist:
   - All tests pass
   - Blind-validator passes
   - Acceptance criteria met
   - Code is refactored and clean
   - Documentation updated
7. Only on full satisfaction does the agent invoke `taskmaster complete <task-id>`.

### Enforcement
- **Prompt-level**: "Only mark complete when..." — declarative gating.
- **Repetition**: the rule appears in `CLAUDE.md.template` four times (lines 124, 159, 332, 370, 595).
- **Never-Do reinforcement**: "Mark task complete without validation" is the third item on the Never-Do list (line 595).
- **Structural**: blind-validator is invoked as a separate agent, so its execution is observable (its output exists) — easier to enforce than internal reasoning.
- **No structural blocker**: the skill cannot prevent the host agent from running `taskmaster complete` without the gate; relies on host-agent compliance with the CLAUDE.md instructions.

### Variations
- **Upstream variant** (`script.py:cmd_validate_prd`): structural verify-before-claim for the PRD artifact — 13 deterministic checks rather than agent invocation.
- **Per-task vs per-checkpoint**: blind-validator runs at task completion; USER-TEST checkpoints add a *user* verification layer every 5 tasks.
- **Full Autonomous mode**: skips USER-TEST checkpoints (auto-completes them) but does not skip blind-validator. The framework treats these as separate concerns.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--blind-validator-exists` (expected): the host harness provides a blind-validator agent. PRD-Taskmaster does not ship this; it assumes it.
- `prd-taskmaster--agent-capability--agent-context-isolation` (expected): the host harness can launch agents with isolated context (no implementation visibility).
- `prd-taskmaster--llm-behavior--validation-bias-from-implementation-knowledge` (expected): an agent that has seen the implementation cannot reliably verify it against spec.
- `prd-taskmaster--development-workflow--prd-is-canonical-spec` (expected): the PRD is the authoritative source of acceptance criteria.

### Protected By Interceptions
- "Mark task complete without validation" — Never-Do list item (`CLAUDE.md.template:595`) — `behavioral-guardrail`.
- Repeated emphasis throughout `CLAUDE.md.template` — `attention-director`.
- The 5-item checklist itself is an interception against the failure mode "treat one passing condition as sufficient".

### Composes With Patterns
- `prd-taskmaster--behavioral--test-first-tdd-cycle` — the VALIDATE phase of the cycle invokes blind-validator.
- `prd-taskmaster--cognitive--goal-backward-smart-metrics` — blind-validator's check is goal-backward by definition.
- `prd-taskmaster--organizational--review-gate-validate-prd` — the upstream PRD-validation review gate.
- `prd-taskmaster--organizational--agent-as-context-isolation` — blind-validator's blindness is achieved via context-isolated subagent invocation.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--verify-before-claim-definition-of-done` — sibling pattern, but BMAD uses persona-based review (multiple personas check) rather than blind validation.
- **OpenSpec**: `verify-change` workflow checks tasks.md completion against spec; no blindness property.
- **Spec Kit**: separate `validate` script invocations; no agent-blindness.
- **Claude Code**: explore agents have no Edit/Write — analog of blindness applied to read-only investigation.

### Theory Linkage
Implements a **quality-theory** position toward `outcome-correct`: completion is judged by external verification of behavioral compliance with the PRD, not by the agent's process-internal sense of done.

Implements a **compliance-theory** stance toward `structure-based`: blindness is engineered structurally (no code access for the validator) rather than persuaded ("be objective"). The framework's other compliance moves (test-first persuasion language) are notably more persuasion-based; blind-validator is its most structurally-engineered compliance gate at the host-agent level.

## Economic Attributes
- **Cost Tier**: medium — separate agent invocation per task completion, with full PRD-context loading.
- **When to Skip**: never per the prompt; the framework lists no escape hatch even for trivial tasks. In practice this is a soft rule subject to host-agent compliance.
- **Tradeoff**: doubled completion cost (implementation work + validator work) in exchange for substantially reduced post-completion rework and PRD-drift.
