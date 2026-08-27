# Pattern: Three-Layer Verification Stack

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/prd-taskmaster.md (Quality Assurance Model section synthesis)
- **Lines**: 240-246
- **Quote** (synthesizing the source files):
> Three-layer:
>
> 1. **Pre-PRD discovery**: 13 questions in 4 buckets force structured input.
> 2. **Post-PRD validation**: 13 deterministic checks (`script.py:cmd_validate_prd`) covering Required Elements (×9 @ 5 pts), Taskmaster-specific (×4 @ 3 pts), and a vague-language penalty (up to −5). Grade thresholds at 91/83/75% map to EXCELLENT / GOOD / ACCEPTABLE / NEEDS_WORK.
> 3. **Post-implementation validation**: `USER-TEST-N` tasks every 5 tasks force human checks; the host `CLAUDE.md` mandates a `blind-validator` agent run before "task complete"; `security-audit.py` runs before the final USER-TEST; `learn-accuracy.py` runs after every 10 tasks.

### Additional Occurrences
- **Layer 1 — discovery**: `SKILL.md:89-115` (13 questions in 4 buckets), `script.py:cmd_validate_prd` checks 1–13 are calibrated to discovery answers being filled in.
- **Layer 2 — PRD validation**: `script.py:255-498` (the entire `cmd_validate_prd` function), `reference/validation-checklist.md:1-286` (the human-readable rubric), `SKILL.md:149-164` (Step 7 invocation).
- **Layer 3 — post-implementation**: `script.py:514-563` (`cmd_gen_test_tasks` inserts USER-TEST every 5 tasks), `SKILL.md:191-202` (Step 9), `SKILL.md.pre-codify:1090-1128` (security-audit before final USER-TEST), `SKILL.md.pre-codify:1043-1080` (learn-accuracy after every 10 tasks), `templates/CLAUDE.md.template:348-370` (blind-validator before task-complete), `templates/CLAUDE.md.template:322-346` ("Continuous Validation" + "Quality Checklist" — 5 validation moments per task).
- The framework report (`frameworks/prd-taskmaster.md:240-246`) names this as the "Quality Assurance Model".

## Pattern Description

PRD-Taskmaster invests verification effort across three temporally-ordered layers, each with a different cost profile and a different failure-mode target:

| Layer | When | Mechanism | Cost source | Defect target |
|---|---|---|---|---|
| **L1: Pre-PRD discovery** | Before any artifact exists | 13 questions in 4 buckets via AskUserQuestion | User attention (~10–20 min for thorough answers) | Missing-input defects (omitted constraints, unstated assumptions) |
| **L2: Post-PRD validation** | After PRD draft, before task generation | 13 deterministic checks in Python (60-pt rubric); −5 vague-language penalty | Agent compute negligible (Python regex); user attention to fix grade-NEEDS_WORK | Spec defects (vague language, missing structure, untestable requirements, no SMART metrics) |
| **L3: Post-implementation** | During and after execution | USER-TEST every 5 tasks (human); blind-validator before each task-complete (LLM agent); security-audit before final USER-TEST (Python); learn-accuracy every 10 tasks (Python) | User attention at every USER-TEST + agent compute for blind-validator + Python compute for audit/accuracy | Implementation defects, spec drift, regression, security oversights, estimation drift |

The economic shape is asymmetric. **Layer 2 is the cheapest** (Python regex; deterministic; runs in milliseconds; zero LLM calls) and pays the highest dividend (catches spec defects when they cost ~1× to fix). **Layer 1 is moderate cost, mostly user-attention**, and pays its dividend by ensuring Layer 2 has good inputs. **Layer 3 is the most expensive** (recurring user attention every 5 tasks + per-task LLM blind-validator runs + per-10-task accuracy analysis) and explicitly hedges the spec-quality bet.

A key feature: **Layer 2 cannot fail-closed**. Even at NEEDS_WORK grade (<75%), the framework only "strongly recommends" fixing (`SKILL.md:164`), not a hard block. This is in contrast to the Step 3 taskmaster-presence gate which is hard-blocking. The framework treats spec quality as a strong-advisory threshold, not a hard threshold — presumably because edge cases exist where the grade is low but the user has good reason to proceed (e.g., a deliberately minimal PRD).

## Underlying Theory

The framework believes **defects have different unit costs at different stages, and verification investment should match the cost asymmetry**:

- **L1's cost basis**: user time at the cheapest possible moment to capture intent (before any artifact exists). Catching a missing constraint here costs one extra question.
- **L2's cost basis**: Python regex compute. Catching vague language or missing structure costs essentially nothing in compute and saves a downstream rewrite of code.
- **L3's cost basis**: user time every 5 tasks, and agent compute per blind-validator run. Catching a behavioral defect here costs more than at L1 or L2 but is still cheaper than catching it after deployment.

The framework's choice to put the **deterministic verifier (L2)** between discovery and execution reflects a belief that:
1. Human discovery answers will not be self-consistent or rigorous (hence L2 needs to verify).
2. LLMs generating PRD content from discovery answers will introduce their own defects (vague language, missing sections, unprioritized requirements) — hence L2 catches both human-input and LLM-generation defects in one pass.
3. Once the PRD passes L2, downstream task generation is trustable enough to proceed to autonomous execution.

L3 is the framework's **hedge against L2 being insufficient**. The 13-check rubric is necessarily incomplete (there are spec defects no regex can detect), so the framework adds human-in-the-loop checkpoints at execution time. The fixed cadence (every 5 tasks) is a forced sampling rate — the framework does not let the agent or user adjust how often L3 fires.

## Mechanism

### Structure

**L1: Discovery (Step 4)**
- 13 questions in 4 buckets:
  - Essential (5): problem, audience, solution, success metrics, constraints.
  - Technical (4): codebase, stack, integrations, performance.
  - Taskmaster-specific (3): prior taskmaster experience, complexity, timeline.
  - Open-ended (1): edge cases, additional context.
- Smart-defaults fallback: "If user provides minimal answers, use best guesses and document assumptions" (`SKILL.md:114`).

**L2: PRD Validation (Step 7)**
- 9 Required-Element checks (5 pts each, 45 pts max): executive summary, user impact, business impact, SMART metrics, user stories with AC, testable functional requirements (vague-word ban), priority labels, REQ-NNN numbering, technical/architecture content.
- 4 Taskmaster-specific checks (3 pts each, 12 pts max): NFR targets with units, task breakdown hints, dependencies identified, out-of-scope defined.
- Vague-language penalty (up to −5 pts): regex over the entire PRD body (`script.py:VAGUE_PATTERN`).
- Grade thresholds: ≥91% EXCELLENT, ≥83% GOOD, ≥75% ACCEPTABLE, <75% NEEDS_WORK.
- Output: "AI judgment: If warnings exist, offer user three options: 1. Proceed with current PRD / 2. Auto-fix warnings / 3. Review and fix manually" (`SKILL.md:159-162`).

**L3: Post-implementation**
- USER-TEST hard-pause every 5 implementation tasks (template at `script.py:532-554` — covers functionality tests, integration tests, acceptance criteria, "If tests fail" instructions).
- Blind-validator agent run before each task-complete (`templates/CLAUDE.md.template:348-370` — "Only mark task complete after blind-validator passes").
- Security-audit before the final USER-TEST (`SKILL.md.pre-codify:1086-1128` — pattern-scan-driven checklist generation).
- Accuracy-learning analysis every 10 tasks (`SKILL.md.pre-codify:1043-1080` — produces an `adjustment_factor` for future estimates).

### Enforcement

- **L1 enforcement**: Step 4 is a mandatory step in the 12-step pipeline; cannot be skipped without exiting the skill.
- **L2 enforcement**: Step 7 is mandatory; the "strongly recommend fixing" language at NEEDS_WORK is the framework's only soft-fail point. Vague-word penalty is automatic and not configurable.
- **L3 enforcement**:
  - USER-TEST cadence is **structurally enforced** (the tasks are inserted into Taskmaster as real tasks via `cmd_gen_test_tasks` — they are not optional reminders, they are work items).
  - Blind-validator gate is enforced by the host CLAUDE.md "Never Do" rule: "Mark task complete without validation" (`templates/CLAUDE.md.template:595`).
  - Security-audit is triggered before the final USER-TEST as a script.
  - Accuracy-learning runs at every USER-TEST (i.e., every 10 implementation tasks).

### Variations

- **Layer 2 grade tolerance**: NEEDS_WORK is soft-fail; ACCEPTABLE / GOOD / EXCELLENT all pass. The framework does not change downstream effort based on grade — a NEEDS_WORK PRD that the user proceeds with anyway is treated identically to an EXCELLENT one. Validation is a *threshold*, not a *modulator*.
- **Mode 3 (Full Autonomous) auto-completes USER-TEST**: this is the only path that weakens L3, by replacing human USER-TEST with automated test execution. Modes 1, 2, and 4 preserve L3 in full.
- **Minimal PRD template** weakens L2: check 5 (user-stories AC) is deliberately constructed to *pass* when no stories are present (`script.py:335` — `passed: stories_ok or not ac_counts`), accommodating the minimal template. This is the framework's only concession to spec-depth scaling.

## Cross-References

### Relies On Assumptions
- **Defect-fix costs increase geometrically across stages** — without this, the asymmetric investment is irrational.
- **Vague-word regex captures most testability defects** — the L2 penalty would be ineffective if vague concepts were expressed in non-flagged words.
- **Human reviewers will engage at USER-TEST** — without honest engagement, L3 collapses.
- **Blind-validator agent exists in the host environment** — `templates/CLAUDE.md.template` invokes it, but it is *not* shipped with the framework.
- **Estimation accuracy is recoverable via a single multiplicative factor** (`learn-accuracy.py`) — i.e., variance is uniform across remaining tasks.

### Protected By Interceptions
- **Vague-word interception** (`script.py:VAGUE_WORDS`): direct enforcement of L2's testability check.
- **"No proceeding without taskmaster detected"** (`SKILL.md:85`): protects the entire stack by preventing spec-without-consumer scenarios.
- **"Mark task complete without validation"** in the Never Do list (`templates/CLAUDE.md.template:595`): protects L3's blind-validator gate from being skipped.

### Composes With Patterns
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — L1 and L2 collectively realize the 95%-of-work spec investment.
- **Fixed checkpoint cadence every five tasks** (`prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md`) — the structural mechanism for L3.
- **Self-calibrating estimation feedback** (`prd-taskmaster--economic--self-calibrating-estimation-feedback.md`) — the meta-verification that L3's estimation premises are valid.

### Instances Across Frameworks
- **BMAD's three-layer adversarial review** (`bmad--economic--three-layer-adversarial-review.md`) is structurally similar but adversarial — separate agents review each other. PRD-Taskmaster's three layers are temporal (different stages of the same workflow), not adversarial (no separate reviewer agents).
- **Spec Kit's** constitutional + planning + execution layers occupy the same temporal position but the verification is much more structural-graph-based (tasks-must-cite-requirements).
- **Get-Shit-Done's** discovery + plan-check-replan + acceptance-test loop is similar in spirit; GSD's plan-check-replan is much more adversarial (re-planning is allowed at any time), while PRD-Taskmaster's L2 is one-shot (re-validate is possible but not a structural part of the workflow).
- **Superpowers** distributes verification more evenly — no single layer is dominant.

### Theory Linkage
This pattern is the framework's **quality-theory** instrument: it implements `process-correct` quality (followed the rubric) but anchors it to `outcome-correct` checks (USER-TEST, blind-validator). The three layers together create a defense-in-depth quality model where each layer hedges the others.

## Economic Attributes
- **Cost Tier**: high cumulatively (especially L3's per-5-task user attention) but each individual layer's per-execution cost is bounded — L2 runs in milliseconds, USER-TEST takes minutes, blind-validator takes ~1–2 minutes per task.
- **When to Skip**: L2 grade can be ignored at NEEDS_WORK (proceed anyway); Mode 3 (Full Autonomous) auto-completes USER-TEST, weakening L3; the minimal PRD template implicitly weakens L2's user-story check. Otherwise, the layers cannot be skipped — they are structural elements of the 12-step workflow.
- **Tradeoff**: Buys defect-prevention at three different cost tiers, each targeting a different defect class. Sacrifices throughput (L3's every-5-tasks pause is ~20% of task slots being human-blocking work items). The asymmetry — cheap automation at L2, expensive human time at L3 — reveals the framework's belief that the cheapest verification (regex at L2) catches the most preventable defects, and human verification at L3 is reserved for the residual that no rubric can detect.
