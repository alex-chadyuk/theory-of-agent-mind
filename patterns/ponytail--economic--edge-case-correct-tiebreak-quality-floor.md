# Pattern: Edge-Case-Correct Tie-Break as Quality Floor on Economizing

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: quality-floor / cost-quality-tradeoff guard
- **Rigidity**: mandatory (rule, not advisory)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 49
- **Quote**:
> Two stdlib options, same size? Take the one that's correct on edge cases. Lazy means writing less code, not picking the flimsier algorithm.

### Additional Occurrences
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:21-22`: the "Robust variant rule" was a measured v4 addition — "between two same-size stdlib options, take the edge-case-correct one."
- `hooks/ponytail-instructions.js:57`: replicated in the fallback ruleset — "Between two same-size stdlib options, pick the one correct on edge cases."
- `scripts/check-rule-copies.js:42-48`: `flimsier algorithm` is one of the **5 rule-invariant phrases** the drift guard asserts survives verbatim in both SKILL.md and AGENTS.md — i.e., the author considers this clause load-bearing enough to byte-protect.
- `benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:116-122` (Residual): honest note that the rule "softened but did not eliminate the naive-algorithm tendency" (task A's spike stats), showing the floor is real but imperfectly enforced.

## Pattern Description

This rule places a hard floor under the cost-cutting: when two options cost the *same* (same size), the agent must pick the one that is correct on edge cases, never the flimsier one. It severs "lazy" from "cheap-but-wrong." The framework explicitly defines the boundary of its own economizing: "Lazy means writing less code, not picking the flimsier algorithm" (`SKILL.md:49`).

Economically, this is a tie-break rule that costs *nothing* (both options are the same size) but prevents a specific failure: an aggressive minimizer drifting toward algorithms that are short but brittle. Because the options are same-size, choosing correctness here is a free quality gain — it does not trade off against the cost goal at all. The rule only activates when cost is held constant, so it is pure quality protection with zero cost penalty.

## Underlying Theory

The belief: a framework that rewards "less code" creates a perverse incentive toward *flimsy* code — naive algorithms that happen to be short (a regex that mostly works, a parser that ignores edge cases). If the framework let that slide, its cost wins would secretly buy brittleness, and the cost-quality inversion would be a lie. The tie-break rule says: economize on *quantity*, never on *correctness*. When quantity is equal, correctness is the only remaining variable, and it is non-negotiable.

The v4 origin is telling — the rule was added *because the benchmark surfaced a naive-algorithm tendency* (`results/...v4...md:21-22`), and the residual note (`:116-122`) honestly records that even with the rule, task A still chose observed-hours-only spike stats over an imputed baseline. The floor is real but the author documents that it is not perfectly enforced — the choice is "at least documented with its upgrade path."

## Mechanism

### Structure
A conditional tie-break: IF two options are the same size, THEN pick the edge-case-correct one. The condition (same size) ensures the quality choice has zero cost.

### Enforcement
- Stated as a rule (`SKILL.md:49`), replicated to all copies + fallback.
- `flimsier algorithm` is a drift-guard invariant (`check-rule-copies.js:42-48`) — CI fails if the phrase disappears from the canonical text.
- Indirectly verified by the correctness gate (`correctness.js`) and adversarial probes, which would catch a flimsy choice that breaks.

### Variations
- Applies specifically to *same-size* options. When the correct option is *larger*, the framework's general bias still favors smaller — but the "When NOT to be lazy" carve-outs (`SKILL.md:76-92`) handle the cases (security, validation) where correctness must win even at a size cost.

## Cross-References

### Relies On Assumptions
- The agent can recognize when two options are "same size" and which is edge-case-correct.
- Without the rule, a minimizer drifts toward flimsy-but-short algorithms (empirically confirmed by the v4 benchmark).

### Protected By Interceptions
- The drift guard's invariant-canary on `flimsier algorithm` (`check-rule-copies.js:42-48`) prevents the rule from being accidentally edited out.
- The correctness/probe apparatus catches flimsy choices that slip through.

### Composes With Patterns
- `ponytail--economic--cost-quality-inversion.md` (this floor is what keeps the inversion honest)
- `ponytail--economic--one-runnable-check-verification-floor.md` (sibling floor — verification minimum)
- `ponytail--economic--self-qa-investment.md` (the invariant-canary protects this rule)

### Instances Across Frameworks
- **BMAD's asymmetric-validation-rigor** and **Claude Code's runtime-verification** invest in catching wrong output, but neither has a zero-cost tie-break rule that forbids flimsy-but-short algorithms. This rule is distinctive to Ponytail precisely *because* Ponytail's optimization pressure (minimize code) creates the flimsiness risk no other framework's pressure creates.

### Theory Linkage
Serves the cost-quality inversion by marking its lower boundary. The inversion holds only while cutting code removes waste; this rule ensures the cutting never removes *correctness*. It encodes the author's awareness that their own optimization target (less code) has a failure mode (flimsy code) and pre-empts it for free whenever cost is held constant.

## Economic Attributes
- **Cost Tier**: low (zero, in fact — it only fires when both options cost the same, so the quality gain is free).
- **When to Skip**: Never explicitly skippable; it is a load-bearing invariant. It simply does not activate unless there are two same-size options to choose between.
- **Tradeoff**: Pure quality gain at zero cost — when size is tied, correctness is chosen for free. The only "sacrifice" is the agent's freedom to grab the first/shorter algorithm reflexively; the rule forces a (cheap) correctness check at the tie. The residual note shows the genuine cost is *enforcement reliability*, not resource spend: the rule is sometimes under-applied, mitigated by the `ponytail:` ceiling comment that at least documents the naive choice's upgrade path.
