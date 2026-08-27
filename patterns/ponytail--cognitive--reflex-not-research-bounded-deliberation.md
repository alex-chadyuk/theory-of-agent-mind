# Pattern: Reflex-Not-Research (Bounded Deliberation / Satisficing)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: resource-estimation / uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 39-40
- **Quote**:
> The ladder is a reflex, not a research project. Two rungs work → take the
> higher one and move on. The first lazy solution that works is the right one.

### Additional Occurrences
- **SKILL.md:48** — "Never stall on an answer you can default." (the anti-stall corollary)
- **SKILL.md:100** — "The shortest path to done is the right path." (the closing satisficing slogan)
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:23** — the empirical origin: "Speed: caveman 136s vs ponytail 228s — ponytail deliberated about what not to build."
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:30-32** — "v2 changes: ... ladder-is-a-reflex clause (anti-deliberation)". The clause was *added in v2* in direct response to a measured latency regression.

## Pattern Description

The elimination ladder is explicitly framed as a **fast, satisficing reflex**, not an optimization search. The agent stops at the *first* working solution ("the first lazy solution that works is the right one"), takes the higher of two viable rungs without comparing further, and does not research the globally-optimal minimal solution. This is classic satisficing: accept the first option that clears the bar rather than searching for the best.

Crucially, this is a **meta-cognitive cap on the framework's own primary mechanism**. The ladder (a multi-step elimination procedure) naturally invites careful, slow deliberation — exactly the behavior that, when applied to "what not to build," produced a 1.7× latency regression in v1. The reflex clause is a deliberate counterweight: it tells the agent to apply the ladder quickly and move on, trading optimality of the simplification for speed of arriving at *a* simplification.

## Underlying Theory

The motivating belief, made visible by measurement: a constrained agent will **over-think the simplification itself**. Once told to minimize, the agent spends tokens and wall-clock time deliberating about *which* minimal solution is most minimal — turning "be lazy" into a research project that costs more than the over-building it was meant to prevent. The v1 benchmark proved this empirically (ponytail v1 was slower than the unconstrained caveman baseline).

Without the bound, the framework's core intervention becomes self-defeating: the cure (deliberate elimination) reproduces the disease (excess cost) in a new form. The reflex clause amplifies a capability the agent has — quick pattern-matching to a good-enough answer — while suppressing the deliberative tendency that the minimize-instruction inadvertently triggers. It encodes a resource-estimate: the value of finding the *most* minimal solution is below the cost of searching for it.

## Mechanism

### Structure
```
run ladder:
  at first rung that holds → take it
  if two rungs hold → take higher, do NOT compare further
  if an answer can be defaulted → default it, do NOT stall to ask
  STOP searching
```
The bound is on *search depth/time*, layered on top of the first-match structure of the ladder.

### Enforcement
- Prose-only, in the always-on ruleset. No timer, no token budget, no hook enforces it.
- Indirectly measured by the benchmark harness (wall-time and token columns in `benchmarks/results/`), which is how the regression that motivated the clause was caught — but the harness is an evaluation rig, not a runtime guard.

### Variations
- The `ultra` level (SKILL.md:69) sharpens the anti-stall corollary: "Ship the one-liner and challenge the rest of the requirement in the same breath" — deliberation is replaced by act-then-question.
- The `lite` level softens it: the agent names the lazier alternative and lets the *user* decide, deferring the satisficing choice rather than making it.

## Cross-References

### Relies On Assumptions
- A constrained agent will over-deliberate about minimization unless explicitly told not to.
- The first working minimal solution is "good enough" — finding the global minimum is not worth the search cost.
- The host model can satisfice reliably (return a good-enough answer fast) rather than exhaustively optimizing.

### Protected By Interceptions
- This pattern *is itself* an anti-deliberation interception protecting the ladder.
- Guarded against over-application by the quality floor: satisficing must still "take the one that's correct on edge cases" (SKILL.md:49), so speed does not license a flimsier algorithm.

### Composes With Patterns
- `ponytail--cognitive--elimination-ladder-first-match-search` (the procedure this clause bounds)
- `ponytail--behavioral--ship-and-question-in-one-response` (the anti-stall behavioral expression)
- `ponytail--organizational--benchmark-driven-iterative-refinement` (this clause was *produced* by that process)

### Instances Across Frameworks
- **get-shit-done** `get-shit-done--cognitive--context-budget-estimation.md` — a different flavor of bounding deliberative cost.
- **claude-code** `claude-code--cognitive--fork-or-inline-resource-estimation.md` — estimating whether deeper work is worth it.
- **AI-SDLC** (`ai-sdlc--economic--rebase-resolver-three-attempt-cap.md`) and **PRD-Taskmaster** (`prd-taskmaster--economic--bounded-autofix-retry-once-skip.md`) cap *retry* loops. Ponytail's distinctive move is capping the *deliberation* loop — bounding the agent's reasoning-time spend on the meta-question of how to be minimal. This is a rarer cost target (most frameworks *want* more deliberation), discovered only because Ponytail measured latency and found its own simplification process was the bottleneck.
- Contrast: most SDLC frameworks (BMAD, ai-sdlc) *expand* deliberation via elicitation loops and multi-stage gates; ponytail uniquely caps it.

### Theory Linkage
Serves the **economy-of-output theory** at the meta level: minimization must minimize its *own* cost too. It is the framework recognizing that an intervention which costs more than the problem it solves is a net loss — a self-aware economic correction baked into the cognition.

## Economic Attributes
- **Cost Tier**: low — its entire purpose is to *reduce* the deliberation cost of applying the ladder.
- **When to Skip**: never within full/ultra; in `lite` the satisficing choice is deferred to the user rather than skipped. The bound also lifts when the user *explicitly* asks for analysis/comparison of options — requested deliberation is treated like requested prose (legitimate), not over-deliberation.
- **Tradeoff**: gains speed and token savings (v2 cut ~31% wall time vs v1) at the cost of occasionally not finding the absolute-minimal solution. The bet, validated by the benchmark, is that the first-working lazy solution is good enough that searching for a better one does not repay its latency/thinking-token cost.
