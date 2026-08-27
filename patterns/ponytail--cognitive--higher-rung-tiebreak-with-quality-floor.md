# Pattern: Higher-Rung Tie-Break With Edge-Case Quality Floor

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning (decision framework)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 39, 49
- **Quote**:
> Two rungs work → take the higher one and move on.
> ...
> Two stdlib options, same size? Take the one that's correct on edge cases. Lazy means writing less code, not picking the flimsier algorithm.

### Additional Occurrences
- **AGENTS.md:21** — "Pick the edge-case-correct option when two stdlib approaches are the same size, lazy means less code, not the flimsier algorithm."
- **hooks/ponytail-instructions.js:57** — fallback preserves: "Between two same-size stdlib options, pick the one correct on edge cases."
- **scripts/check-rule-copies.js:44** — `'flimsier algorithm'` is one of the five asserted rule invariants; the tie-break floor is treated as load-bearing prose that must survive verbatim everywhere.
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:22** — the "Robust variant rule (5.3)" was an *added* v4 hardening: "between two same-size stdlib options, take the edge-case-correct one."

## Pattern Description

When the elimination ladder yields more than one viable option, two tie-break rules resolve the choice along two different axes:

1. **Vertical tie-break (the higher rung wins):** if two ladder rungs both produce a working solution, take the one higher on the ladder (closer to "don't build it"). This biases toward the more aggressive simplification.

2. **Horizontal tie-break (the quality floor):** if two options at the *same* rung are the same size (e.g., two stdlib calls of equal length), take the one that is correct on edge cases. Size is not the sole criterion among equals — robustness breaks the tie.

The second rule is the more interesting cognitive move: it inserts a **correctness floor under the minimization objective**. "Lazy means writing less code, not picking the flimsier algorithm." It prevents the optimizer from collapsing into "shortest wins regardless," recognizing that two equal-length options can differ in correctness and that minimization must not be used to justify a worse algorithm.

## Underlying Theory

The belief is that a minimization instruction, taken literally, will be **mis-applied as a license for sloppiness** — the agent might read "fewest lines" as "any short thing" and pick a fragile algorithm because it happens to be terse. The framework distinguishes *laziness as efficiency* (less code) from *laziness as carelessness* (worse code), a distinction stated in the opening persona line ("Lazy means efficient, not careless," SKILL.md:18).

This pattern was added empirically: the v4 benchmark (`results/2026-06-12-v4-hardening-vs-caveman.md`) shows the rule was introduced because the agent's naive-algorithm tendency needed an explicit counterweight. Even then the authors note a *residual* (the spike-stats task still chose a naive estimator), so the rule "softened but did not eliminate the naive-algorithm tendency." The quality floor amplifies the agent's latent ability to pick the robust option, which the bare minimize-instruction was actively suppressing.

## Mechanism

### Structure
```
candidates = ladder.viableOptions()
if span multiple rungs:
    pick highest rung           # vertical tie-break
if same rung AND same size:
    pick edge-case-correct one  # horizontal tie-break (quality floor)
```
The floor is a guard clause on the size objective, not a separate search.

### Enforcement
- Prose-only in the ruleset; one of the five CI-asserted invariants (`'flimsier algorithm'`) so it cannot be silently dropped from any copy.
- Reinforced in ponytail-review by the boundary that correctness/robustness bugs "go to a normal review pass, not this one" (review:52-53) — the review skill is told *not* to flag a robust-but-slightly-longer choice as bloat.

### Variations
- The vertical tie-break (higher rung) is universal across levels.
- The horizontal quality floor is the same at all levels but is the residual-prone one — the v4 writeup documents it as incompletely effective on a 3.2σ-stats task.

## Cross-References

### Relies On Assumptions
- An agent told to minimize will, by default, conflate "shortest" with "best" and pick fragile algorithms.
- Edge-case correctness is a meaningful, recognizable distinction between same-size options.
- The host model can recognize which of two equal-length options is more robust (a capability that degrades on weak models).

### Protected By Interceptions
- This pattern *is* an interception — it guards the minimization objective against over-application into flimsiness.
- The "When NOT to be lazy" list (SKILL.md:76-92) is the broader version of the same guard for safety/validation paths.

### Composes With Patterns
- `ponytail--cognitive--elimination-ladder-first-match-search` (resolves ties the ladder produces)
- `ponytail--cognitive--reflex-not-research-bounded-deliberation` (the floor must not reopen a research project; pick robust *and* move on)
- `ponytail--behavioral--carve-out-when-not-to-be-lazy` (the macro-level quality floor)

### Instances Across Frameworks
- **get-shit-done** `get-shit-done--cognitive--quality-degradation-awareness.md` — analogous awareness that an efficiency push can degrade quality.
- **open-spec** `open-spec--cognitive--calibrated-severity-selection.md` — a different calibration of "don't over- or under-react."

### Theory Linkage
Serves the **economy-of-output theory** while bounding it with a **quality theory**: minimization is the objective, but correctness is an inviolable constraint, not a tradeable one. The pattern is where ponytail explicitly refuses to let its economic objective override correctness among equals.

## Economic Attributes
- **Cost Tier**: low — a one-step comparison among already-found candidates.
- **When to Skip**: never; it is the safeguard that keeps minimization honest.
- **Tradeoff**: gains robustness at zero size cost (only triggers among same-size options); the residual case shows it can fail to bind when the robust option is genuinely larger.
