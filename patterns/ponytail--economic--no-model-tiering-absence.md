# Pattern: No Model Tiering — Makes the SAME Model Cheaper (Informative Absence)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff (absence of model-tiering)
- **Rigidity**: emergent (the absence is a deliberate design choice)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md (entire body) + hooks/ponytail-config.js (entire file)
- **Lines**: SKILL.md 1-101; ponytail-config.js 1-103
- **Quote**: Neither the runtime ruleset nor the configuration resolver references model selection, model tiering, or per-task model assignment. The only "modes" in `ponytail-config.js:17-18` are intensity levels (`off/lite/full/ultra/review`), not model tiers. The skill operates against whatever model the host provides.

### Additional Occurrences
- `benchmarks/promptfooconfig.yaml:11-17`: the benchmark runs the *same* skill across Haiku, Sonnet, AND Opus, reporting savings "on every model" (`benchmarks/README.md:59`) — the framework's value is that it makes each model cheaper, not that it routes between them.
- `benchmarks/README.md:33-59`: the results table holds the model column constant and varies the *arm* (baseline/caveman/ponytail). The intervention is orthogonal to model choice.
- `README.md:22-23`: "Median of 10 runs across Haiku, Sonnet, and Opus." — model-tier-agnostic savings: the same gains hold WITHIN the Claude capability tier (Haiku/Sonnet/Opus). This is tier-agnostic, NOT family-agnostic — the framework does not claim the gains transfer across vendors, and the llama3.2 non-transfer (see [[ponytail--llm-behavior--tuned-and-benchmarked-on-claude]]) marks the capability floor where they stop.
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:11-12`: "same model for all 16 runs" — head-to-head holds the model fixed; the saving comes entirely from behavior, not routing.
- `benchmarks/results/2026-06-15-llama3.2-local.md:43-46`: the *one* place model strength matters — and it is framed as a *floor* (instruction-following capability), not a *tier the framework selects*.

## Pattern Description

Ponytail has **no model-tiering layer at all** — and this absence is the inverse of how every model-tiering framework in the KB saves money. BMAD, Claude Code, and Get-Shit-Done save cost by *routing tasks to cheaper models* (haiku for exploration, opus for planning). Ponytail saves cost by making the *same* model emit less. The benchmark holds the model constant (Haiku, or Sonnet, or Opus) and varies only whether the ponytail skill is active; the 47–77% cost reduction is achieved without ever changing the model.

This is a categorically different cost lever. Model tiering optimizes *price per token*; Ponytail optimizes *number of tokens*. The two are independent and composable — a model-tiering framework and Ponytail could stack — but Ponytail deliberately occupies only the token-quantity axis and leaves model selection entirely to the host. There is no `--model` flag, no per-task model assignment, no notion that some tasks deserve a cheaper model.

## Underlying Theory

The implicit claim: the dominant variable in an LLM coding agent's cost is *how much it writes*, not *which model writes it*. If the agent over-builds, a cheaper model just over-builds more cheaply per token — the waste remains. By attacking output quantity directly, Ponytail captures a saving that compounds across *all* models simultaneously ("on every model," `benchmarks/README.md:59`), rather than a saving that depends on correctly routing each task to the right tier.

A second belief, consistent with the framework's broader minimalism: model tiering adds a configuration knob, a routing decision, and a failure mode (wrong tier → wrong quality). Ponytail's "Does it need a config file? No" stance (`README.md:179-180`) extends to model choice — exposing a tiering knob would violate the framework's own YAGNI. Why add a routing layer when the same model, told to write less, is already 47–77% cheaper?

A third, subtler point from the negative result: Ponytail *does* depend on model *capability* (instruction-following), but it treats this as a **floor**, not a **tier**. On llama3.2 the skill fails (`results/2026-06-15-llama3.2-local.md:34-46`) — but the framework's response is "use a model above the floor," not "route llama3.2 to a different role." There is no graceful degradation across tiers; there is a capability threshold below which the framework simply does not work.

## Mechanism

### Structure
The cost-saving mechanism is purely behavioral (the ladder + rules + output cap), applied uniformly regardless of model. The only model-related concept is an implicit *minimum capability floor* (Claude Haiku-class instruction-following).

### Enforcement
- No enforcement needed — the absence is structural. There is no model-selection code to enforce.
- The benchmark *demonstrates* the model-independence by running identical prompts across three tiers and showing savings on each.

### Variations
- **None at the model layer.** The intensity dial (lite/full/ultra) varies *how much* the same model economizes, never *which* model runs.

## Cross-References

### Relies On Assumptions
- Output quantity, not model price-per-token, is the dominant cost variable for over-building agents.
- A capability *floor* (strong instruction-following) exists below which the skill fails — but above it, tiering is unnecessary.
- Users prefer no model knob (consistent with "no config file").

### Protected By Interceptions
- None specific — the absence is the point. The llama3.2 negative result is the honest disclosure that the floor exists.

### Composes With Patterns
- `ponytail--economic--cost-quality-inversion.md` (the token-quantity saving that tiering cannot capture)
- `ponytail--economic--instruction-following-floor-absence.md` (the capability floor, the *one* model-dependence)
- `ponytail--economic--cheapest-token-is-the-uncreated-one.md`

### Instances Across Frameworks
- **BMAD** (`bmad--economic--model-tiering-cost-optimization.md`): routes models by task — the opposite lever.
- **Claude Code** (`claude-code--economic--model-tiering-haiku-for-exploration.md`): haiku for cheap exploration.
- **PRD-Taskmaster** (`prd-taskmaster--economic--uniform-model-allocation-absence.md`) and **Spec Kit** (`spec-kit--economic--uniform-model-allocation.md`): also *absent* model tiering — but for a different reason. Those frameworks rely on *upstream spec/process quality* and treat model choice as out of scope. Ponytail's absence is distinct: it actively makes the chosen model cheaper via behavioral suppression, and proves the saving holds across every tier. Ponytail is the only "no-tiering" framework that *measures* a model-independent cost win.

### Theory Linkage
Negative-space evidence for Ponytail's core theory: the agent's cost problem is over-production, not under-pricing. Attacking quantity beats attacking price because quantity-waste exists on every model. Model tiering is therefore not just unnecessary but a category error for the failure mode Ponytail targets.

## Economic Attributes
- **Cost Tier**: low (the framework forgoes building a tiering layer, and its behavioral saving stacks on top of whatever model the user already pays for).
- **When to Skip**: The pattern *is* the skip — there is no tiering layer to disable. A user wanting a cheaper model selects it at the host level, outside Ponytail, and Ponytail's saving applies on top.
- **Tradeoff**: Forgoes the price-per-token savings model-tiering frameworks achieve, in exchange for (1) a saving that compounds across all models, (2) zero configuration/routing complexity, (3) composability with any external tiering. The cost: a hard capability floor (no graceful degradation below Haiku-class instruction-following) rather than the soft degradation a tiering system could offer.
