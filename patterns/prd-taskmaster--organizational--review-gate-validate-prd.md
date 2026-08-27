# Pattern: Review Gate — Validate PRD with Numeric Grade Threshold

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: review-gate
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 149–164
- **Quote**:
> ### Step 7: Validate PRD Quality
>
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py validate-prd --input .taskmaster/docs/prd.md
> ```
>
> Returns JSON: `score`, `max_score`, `grade`, `checks` (13 items), `warnings`.
>
> **Grading**: EXCELLENT (91%+), GOOD (83-90%), ACCEPTABLE (75-82%), NEEDS_WORK (<75%).
>
> **AI judgment**: If warnings exist, offer user three options:
> 1. Proceed with current PRD
> 2. Auto-fix warnings
> 3. Review and fix manually
>
> If grade is NEEDS_WORK, strongly recommend fixing before proceeding.

### Additional Occurrences
- `prd-taskmaster/script.py:255–498` — full `cmd_validate_prd` implementation: 13 checks across 3 categories, vague-language penalty, scoring, grade thresholds.
- `prd-taskmaster/reference/validation-checklist.md:88–162` — human-readable counterpart to the regex-based validator.
- `prd-taskmaster/reference/validation-checklist.md` (Section 11) — manual validation checklist for human review beyond automated checks.
- `prd-taskmaster/templates/CLAUDE.md.template:148–159` — runtime review gate (blind-validator agent) at task-completion level.

## Pattern Description

Step 7 of the pipeline is a **deterministic review gate** that grades the PRD against 13 numeric checks before allowing progression. The gate has three layers:

1. **Score calculation** (`script.py:cmd_validate_prd`):
   - 9 "Required Elements" checks × 5 points = 45 points possible.
   - 4 "Taskmaster-specific" checks × 3 points = 12 points possible.
   - Vague-language penalty: up to −5 points.
   - Total: 57-point ceiling, 0-point floor.

2. **Grade thresholds**:
   - EXCELLENT: ≥91% of max_score.
   - GOOD: 83–90%.
   - ACCEPTABLE: 75–82%.
   - NEEDS_WORK: <75%.

3. **Warning handling**: warnings (vague-language matches, missing-detail flags) trigger a 3-option fan-out: proceed / auto-fix / manual fix.

The gate is **soft-blocking**: NEEDS_WORK does not hard-stop the pipeline; it triggers "strongly recommend fixing before proceeding". The framework explicitly chooses advisory over blocking at this gate, in contrast to Step 3's hard-block on taskmaster detection.

The 13 checks are calibrated against the comprehensive PRD template's section structure. Their categories map back onto the four-bucket discovery: required elements ↔ essentials + technical, taskmaster-specific ↔ taskmaster-bucket questions.

A second review gate appears at runtime (post-handoff): `blind-validator` runs at every task completion (`CLAUDE.md.template:159`), checking that the implementation matches the PRD's acceptance criteria. The two gates work in series: Step 7 validates the PRD as a spec; blind-validator validates each implementation against the validated spec.

## Underlying Theory

The framework's belief is that PRD quality is too consequential to delegate to LLM eyeballing — a mediocre PRD silently produces mediocre task lists, which produce mediocre implementations. By imposing a deterministic numeric rubric, the framework engineers a *minimum quality floor* below which the pipeline raises a flag.

The choice of 13 checks reflects an empirical balance: too few checks miss known failure patterns; too many checks generate false alarms and pipeline friction. The 9-required-checks (each worth 5 points) capture the load-bearing sections (executive summary, problem, goals, stories, requirements, technical); the 4-taskmaster-specific checks (each worth 3 points) capture features that matter only for the Taskmaster handoff (NFR targets, task hints, dependencies, out-of-scope).

The vague-language penalty captures a separate failure mode: well-structured PRDs that *contain* the required sections but fill them with un-quantified prose. The 15-word vague list is the regex's coverage strategy; the −5-point cap prevents one-off matches from sinking an otherwise-good PRD.

The thresholds (91/83/75) are uncalibrated magic numbers — they don't correspond to any external standard. They reflect the framework author's judgment of where "good enough" sits. The 75% NEEDS_WORK threshold is the soft-block point.

The choice of advisory rather than hard-block reflects a tradeoff: hard-blocking on numeric grade would frustrate users with PRDs that score 73% but are substantively fine; soft-blocking surfaces the issue without forcing a fix. The framework bets that users will respond to "strongly recommend fixing" prose more often than they would respond to a hard refusal.

## Mechanism

### Structure
1. **Trigger**: Step 7 unconditionally after Step 6 (PRD generation).
2. **Action**: `script.py validate-prd --input <prd_path>`.
3. **Evaluation**:
   - 13 named checks evaluated against the PRD text.
   - Score sum minus vague-language penalty.
   - Grade lookup against thresholds.
4. **Output**: JSON with `score`, `max_score`, `percentage`, `grade`, `checks`, `warnings`, `vague_penalty`.
5. **Branching**:
   - If warnings: 3-option fan-out (proceed / auto-fix / manual fix).
   - If NEEDS_WORK grade: prompt-level "strongly recommend fixing".
   - Otherwise: proceed to Step 8.

### Enforcement
- **Mandatory at Step 7**: every PRD passes through validation; no skip path.
- **Numeric output**: scores are deterministic — different runs produce identical grades for the same PRD.
- **Soft-block on NEEDS_WORK**: prompt-level advisory, not script-level hard refusal.
- **Validator regex hardcoded**: vague-language list is fixed in code (15 words); no per-project override.

### Variations
- **Vacuous-pass exceptions**: Check 5 (`stories_ok or not ac_counts`) passes if no user stories exist (minimal template); Check 10 (`has_nfr_targets or not nfr_section`) passes if no NFR section exists. The framework allows missing sections to score as pass for templates that don't require them.
- **Three response paths to warnings**: proceed / auto-fix / manual — the framework offers calibrated user choices rather than mandating one response.
- **Runtime variant**: blind-validator at task completion is the per-implementation analog of this PRD-level gate.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--prefers-vague-without-pressure` (expected): without a vague-language regex, LLMs default to qualitative prose.
- `prd-taskmaster--development-workflow--13-checks-cover-quality` (expected): the 13-check rubric captures most quality dimensions.
- `prd-taskmaster--user-interaction--responds-to-soft-advisory` (expected): users will fix NEEDS_WORK PRDs when advised, even without hard-blocking.

### Protected By Interceptions
- Vague-language regex (`script.py:VAGUE_PATTERN`) — `failure-mode-countermeasure` against qualitative drift.
- "If grade is NEEDS_WORK, strongly recommend fixing before proceeding" — `attention-director`.
- Section-existence checks — `behavioral-guardrail` against PRDs that skip mandatory sections.

### Composes With Patterns
- `prd-taskmaster--organizational--pipeline-twelve-step` — review gate is Step 7.
- `prd-taskmaster--cognitive--goal-backward-smart-metrics` — the rubric encodes goal-backward criteria (Check 4: SMART; Check 5: AC counts; Check 10: quantified NFRs).
- `prd-taskmaster--behavioral--verify-before-claim-blind-validator` — the runtime sibling gate.
- `prd-taskmaster--cognitive--four-bucket-discovery-decomposition` — bucket categories map onto check categories.

### Instances Across Frameworks
- **BMAD**: review gates at sprint boundaries; less numeric, more persona-driven.
- **OpenSpec**: `verify-change` gate; deterministic but no numeric grade.
- **Spec Kit**: validate-spec script gates; no scoring rubric.
- **Get-Shit-Done**: planner agent has scoring; closer in spirit but at planning phase.

### Theory Linkage
Implements a **quality-theory** position blending `process-correct` (the rubric checks process artifacts: did you write Goals, did you number REQs?) and `outcome-correct` (Check 4 quantification, Check 10 NFR targets — measurable outcomes). The 13 checks are mostly process-checks; the vague-language penalty injects outcome-pressure.

Also implements **compliance-theory** toward `structure-based`: the gate is a deterministic computation, not a persuasion ("please write a good PRD").

## Economic Attributes
- **Cost Tier**: low — single regex-heavy script call per PRD.
- **When to Skip**: never (mandatory at Step 7); but the soft-block on NEEDS_WORK lets users proceed with low-grade PRDs at their own risk.
- **Tradeoff**: deterministic quality floor in exchange for rubric inflexibility — PRDs whose value lies outside the 13-check axes (e.g. excellent narrative, weak structure) score lower than they should.
