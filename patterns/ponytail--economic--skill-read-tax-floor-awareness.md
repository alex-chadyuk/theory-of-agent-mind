# Pattern: Skill-Read-Tax Floor Awareness (When the Intervention Costs More Than It Saves)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: diminishing-returns / overhead-awareness
- **Rigidity**: emergent (an honest disclosure, not an enforced rule)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md
- **Lines**: 24-26, 69-71
- **Quote**:
> 4. Floor effect: on already-minimal tasks (csv-sum) both skills pay ~3k tokens
>    skill-read tax over baseline.
> [...]
> Remaining ~3.6k floor tax vs baseline on trivial tasks is mostly the
> benchmark's explicit SKILL.md read — production sessions get rules injected
> by the SessionStart hook and don't pay it.

### Additional Occurrences
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:13`: the csv-sum row shows ponytail at 26,867 tok vs baseline 22,607 — ponytail is *more* expensive on this already-minimal task because there is no over-building to cut, only the skill-read overhead.
- `benchmarks/results/2026-06-12-caveman-vs-ponytail.md:42-44` (v3): SKILL.md compressed 115→95 lines specifically to "cut read cost per invocation" — reducing the floor tax.
- `benchmarks/README.md:79`: production injects-once-and-caches, so the floor tax is a benchmark artifact, not a production cost.
- `benchmarks/results/2026-06-15-llama3.2-local.md:43-46`: the extreme case — on a weak model, the skill "partially absorbs the ponytail rules and then adds extra prose justifying its choices — paying the complexity cost without getting the minimalism benefit." The overhead exceeds the benefit entirely.

## Pattern Description

Ponytail explicitly acknowledges that its intervention has a *fixed overhead* — the cost of reading/injecting the ~3k-token ruleset — and that on already-minimal tasks this overhead can *exceed* the savings, leaving the skill net-negative versus baseline. This is the "floor effect" (`results/...md:24-26`): when there is no over-building to cut (e.g., a 6-line csv-sum), the skill-read tax is pure cost with no offsetting benefit.

This is a rare and honest piece of economic self-awareness: the framework names the regime where it does *not* pay off. It is the cost-benefit dual of diminishing returns — not "more effort stops paying" but "the intervention's fixed overhead exceeds its variable benefit when the benefit is near zero." The framework's responses are economically rational: (1) compress the ruleset to lower the fixed cost (v3, 115→95 lines), and (2) shift the cost to a cached, once-paid SessionStart injection so production doesn't pay the per-call tax (`benchmarks/README.md:79`).

The llama3.2 result (`results/2026-06-15-llama3.2-local.md`) is the floor effect at its worst: a weak model pays the *complexity* cost of absorbing the rules but, lacking the instruction-following to act on them, gets none of the minimalism benefit — net-negative across the board (+27% time, −5% LOC instead of −80%).

## Underlying Theory

The belief: every always-on intervention has a fixed cost (the bytes it injects, the tokens to read it) and a variable benefit (the over-building it removes, which scales with how much the task would otherwise be over-built). On large/bloat-prone tasks the variable benefit dwarfs the fixed cost; on trivial tasks the fixed cost dominates. An honest economic framework must name this break-even point rather than claim universal savings.

The framework's design responses follow directly from the model: lower the fixed cost (compress the ruleset, cache the injection) so the break-even task size shrinks, and disclose that on already-minimal work the skill is roughly break-even-or-slightly-negative. This honesty is itself an economic asset — it preempts the criticism that a skeptic's trivial-task benchmark would otherwise land.

## Mechanism

### Structure
A net = (variable benefit) − (fixed overhead) model:
- Large bloat-prone task → benefit >> overhead → big net win.
- Trivial already-minimal task → benefit ≈ 0, overhead ≈ 3k tokens → net slightly negative.
- Weak model → benefit ≈ 0 (rules don't fire) → overhead dominates → net negative.

### Enforcement
- Not enforced (it is a disclosure). Mitigated by:
  - SKILL.md compression (lower fixed cost).
  - SessionStart-once injection + prompt-caching (amortize fixed cost across the session).

### Variations
- **Benchmark (single-shot)**: pays the read tax every call — worst case, explicitly disclosed.
- **Production (SessionStart + cache)**: pays it once — the tax "they don't pay it" (`results/...md:71`).

## Cross-References

### Relies On Assumptions
- The intervention's benefit scales with the task's over-building potential; its cost is roughly fixed.
- Production prompt-caching makes the fixed cost a one-time spend.

### Protected By Interceptions
- None — this is a disclosure of a limitation, not a defended rule. The mitigations (compression, caching) are the economic response.

### Composes With Patterns
- `ponytail--economic--mode-filtered-context-budget.md` (the caching/filtering that mitigates the floor tax)
- `ponytail--economic--diminishing-returns-defer-optimization.md` (sibling cost-curve awareness)
- `ponytail--economic--instruction-following-floor-absence.md` (the model-capability version of the floor)

### Instances Across Frameworks
- **AI-SDLC** (`ai-sdlc--economic--docs-only-pipeline-short-circuit.md`) short-circuits the pipeline for trivial work to avoid paying full overhead. Ponytail does not short-circuit — it cannot, being always-on — but it *discloses* the break-even point and lowers its fixed cost instead. This explicit acknowledgment that the intervention's overhead can exceed its benefit on trivial tasks is unusually candid; most frameworks claim uniform value.

### Theory Linkage
Serves the framework's empirical/credibility theory: by measuring and disclosing the floor where the skill is net-negative, Ponytail makes its savings claims precise (large/bloat-prone tasks) rather than universal — and the disclosure is the honesty that makes the headline numbers trustworthy. It is the economic boundary of the cost-quality inversion: below a task-size floor, the fixed overhead wins.

## Economic Attributes
- **Cost Tier**: low (the floor tax is ~3k tokens, once-paid in production via caching).
- **When to Skip**: On a stream of genuinely trivial tasks where over-building is impossible, the skill provides little benefit — though the SessionStart-cached injection makes the residual cost negligible, so there is rarely reason to disable it. On a sub-floor model (below Haiku-class), the skill is net-negative and should be skipped (`off` mode).
- **Tradeoff**: The framework accepts a small fixed overhead (the skill-read tax) in exchange for large variable savings on bloat-prone tasks. On trivial tasks this is a slight net loss, mitigated by compression + caching. The honest disclosure trades a marketing claim of universal savings for credibility — and pre-empts the trivial-task counter-benchmark a skeptic would run.
