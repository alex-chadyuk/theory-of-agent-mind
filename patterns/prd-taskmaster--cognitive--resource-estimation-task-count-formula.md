# Pattern: Resource Estimation via Task-Count Formula

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: resource-estimation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 501–512
- **Quote**:
> def cmd_calc_tasks(args: argparse.Namespace) -> None:
>     """Calculate recommended task count: requirements * 1.5, clamped 10-40."""
>     raw = math.ceil(args.requirements * 1.5)
>     recommended = max(10, min(40, raw))
>     emit({
>         "ok": True,
>         "requirements_count": args.requirements,
>         "raw_calculation": raw,
>         "recommended": recommended,
>         "formula": "ceil(requirements * 1.5), clamped [10, 40]",
>     })

### Additional Occurrences
- `prd-taskmaster/SKILL.md:170–175` — Step 8 is structured around this formula's output: `numTasks=<recommended>` is passed to Taskmaster's `parse_prd`.
- `prd-taskmaster/reference/taskmaster-integration-guide.md` (task-sizing taxonomy) — Small 2–4h / Medium 4–8h / Large 8–16h / "Extra Large 16+ should be broken down — taskmaster will struggle". The taxonomy is the human-readable counterpart to the formula.
- `prd-taskmaster/.taskmaster/scripts/learn-accuracy.py` — applies an `adjustment_factor` to estimates downstream of the formula (estimation refinement).
- `prd-taskmaster/SKILL.md.pre-codify:1057` — accuracy learning runs every 10 tasks at USER-TEST checkpoints, feeding back into estimates.

## Pattern Description

Task count is computed by a **closed-form formula**: `ceil(requirements_count × 1.5)`, then clamped to the interval [10, 40]. The agent does not estimate task count by judgment; it computes it. The result is passed directly to Taskmaster's `parse_prd` as `numTasks`.

The formula encodes three resource-estimation decisions:

1. **Multiplier 1.5**: each requirement decomposes into approximately 1.5 implementation tasks on average — accounting for setup tasks, test tasks, and integration tasks that don't map 1-to-1 with a single requirement.
2. **Lower clamp at 10**: small PRDs (few REQs) still need a minimum of 10 tasks for the granularity to be useful — below this, tasks are too coarse for tracking and parallelization.
3. **Upper clamp at 40**: above 40 tasks, Taskmaster's task generation degrades (this is implicit in the cap; the integration guide makes the related observation that "Extra Large 16+ tasks should be broken down — taskmaster will struggle").

Layered on top of the formula are two refinement loops:
- **Sizing taxonomy** (Small/Medium/Large/XL with hour ranges): per-task estimates that complement the count.
- **Accuracy learning**: as tasks complete, the actual:estimated ratio adjusts future estimates (`learn-accuracy.py`).

The combination is a two-tier estimate: count first (formula), per-task duration second (taxonomy + per-task TODO learning).

## Underlying Theory

The framework's belief is that LLM-generated task counts are systematically too low — agents see a feature, imagine the happy path, and propose a thin task list that omits setup, tests, integration, edge cases, and integration friction. The 1.5× multiplier is the framework's empirical correction.

The clamps reflect a known failure mode of Taskmaster itself (the wrapped tool): below 10 tasks it produces meaningless granularity; above 40 it degrades. The framework wraps Taskmaster's *competence band* into the formula.

The choice of a closed-form formula rather than an LLM-judgment call is deliberate: the framework's "AI handles judgment, script handles mechanics" principle (`SKILL.md:21`) classifies task-count as mechanics. The number is too consequential (it sets the granularity of the entire downstream task graph) to leave to per-invocation LLM variance.

The accuracy-learning layer adds *experiential* calibration on top of the *structural* formula: the formula handles cold-start estimation, the learner handles in-flight correction. The two layers compose because they operate at different granularities (formula → count; learner → per-task duration multiplier).

## Mechanism

### Structure
1. **Discovery (Step 4)**: requirements are surfaced via Bucket-1 questions plus the four-bucket discovery's full sweep.
2. **PRD generation (Step 6)**: requirements are reified as REQ-NNN entries.
3. **PRD validation (Step 7)**: `count_requirements(text)` (script.py:62–64) counts unique `REQ-\d{3}` patterns.
4. **Task-count calc (Step 8)**: `cmd_calc_tasks --requirements <count>` returns `recommended`.
5. **Taskmaster handoff**: `parse_prd numTasks=<recommended>`.
6. **Per-task estimation**: agent applies the size-taxonomy hour ranges and any prior-session adjustment factor.
7. **Time tracking** (execution mode): `track-time.py` records actuals.
8. **Calibration**: `learn-accuracy.py` updates `adjustment_factor`.
9. **Future estimates**: scaled by `adjustment_factor`.

### Enforcement
- **Mandatory script call**: Step 8 (`SKILL.md:170–175`) routes through `script.py calc-tasks`; the agent does not compute the number itself.
- **Formula transparency**: the JSON response includes the formula string (`"formula": "ceil(requirements * 1.5), clamped [10, 40]"`) — enforcement by traceability.
- **Counted, not estimated**: requirements are counted by regex, not by agent eyeballing. The agent cannot fudge the input to the formula.

### Variations
- **Below clamp** (`requirements * 1.5 < 10`): `recommended = 10`. Small PRDs still get standard task scaffolding.
- **Above clamp** (`requirements * 1.5 > 40`): `recommended = 40`. Forces the user to either reduce REQ count or accept coarse-grained tasks.
- **Within band**: formula applies linearly.
- **Refinement layer**: per-task hours are not formula-driven; they use the size taxonomy and learned adjustment factor (a different pattern: `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration`).

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--requirements-to-tasks-multiplier-stable` (expected): 1.5× is approximately correct across feature types. Likely to drift for analysis-heavy or research-heavy features.
- `prd-taskmaster--agent-capability--taskmaster-competence-band` (expected): Taskmaster works well in [10, 40]-task range and degrades outside.
- `prd-taskmaster--llm-behavior--task-count-underestimation` (expected): LLMs systematically underestimate task counts unless corrected.

### Protected By Interceptions
- The clamp itself is a `behavioral-guardrail` against extreme inputs.
- Validation Check 8 ("Requirements are numbered REQ-NNN") — gates the formula's input quality. If REQs aren't numbered, the count is 0 and the recommended value collapses to the lower clamp.

### Composes With Patterns
- `prd-taskmaster--cognitive--metacognitive-accuracy-self-calibration` — the per-task duration refinement that complements the count formula.
- `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks` — the formula is the cascade narrowing-step from REQ count to task count.
- `prd-taskmaster--cognitive--analogical-prd-templating` — the named feature patterns provide pre-computed task counts that should match the formula.

### Instances Across Frameworks
- **BMAD**: no closed-form task-count formula; relies on persona judgment.
- **OpenSpec**: artifact graph drives count organically (one task per behavioral spec).
- **Spec Kit**: `/tasks` slash command generates tasks but no formula constrains the output.

### Theory Linkage
Implements a **compliance-theory** position toward `structure-based`: a load-bearing decision (task count) is delegated to a deterministic formula rather than to LLM judgment. The script-mechanics / AI-judgment separation principle is materialized here.

Also serves **autonomy-theory**: the formula reduces the decision space the agent must traverse, allowing higher autonomy (Full mode) without losing predictability.

## Economic Attributes
- **Cost Tier**: low — single arithmetic operation, no model calls.
- **When to Skip**: never (mandatory at Step 8). The formula is the only sanctioned source of `numTasks`.
- **Tradeoff**: estimation predictability and Taskmaster competence-band fitting in exchange for inflexibility — the formula cannot adapt to PRDs whose requirements have wildly different granularity (e.g. 5 epic-scale REQs vs. 5 atomic-scale REQs both yield 10 tasks).
