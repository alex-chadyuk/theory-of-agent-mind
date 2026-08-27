# Interception: "The Ladder Is a Reflex, Not a Research Project"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Deliberation latency — once told to minimize, the agent over-thinks *which* minimal solution is optimal, comparing rungs and researching "the best approach," spending more tokens/time deciding what not to build than building
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 39-40
- **Quote**:
> The ladder is a reflex, not a research project. Two rungs work → take the
> higher one and move on. The first lazy solution that works is the right one.

## The Interception

### Trigger
The reasoning trajectory "let me research / compare / evaluate which of these minimal options is best" — i.e., the agent applying the ladder *as an optimization search* rather than a first-match scan. Triggers whenever more than one rung could plausibly satisfy the request.

### Redirect
Stop searching the moment a working rung is found. If two rungs both work, take the higher (lazier) one and proceed — no comparison, no benchmarking, no "best approach" investigation. "The first lazy solution that works is the right one" makes good-enough terminal.

### Mechanism
Inline prompt text that reframes the ladder's epistemic status: it is a *reflex* (fast, bounded, satisficing) not a *research project* (slow, exhaustive, optimizing). The phrase "move on" is an explicit termination instruction for the deliberation loop.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent, now primed to be minimal, generates and weighs three minimal candidates, writes comparison prose, maybe runs mental benchmarks — converting the constraint into a new form of over-work. The v1 benchmark documented exactly this: ponytail v1 took 228s vs caveman's 136s because "ponytail deliberated about what not to build" (results/2026-06-12-caveman-vs-ponytail.md:23, :18-23).

### How Common Is This Failure
Empirically observed and measured — it was a *regression introduced by the framework itself* (v1 was slower than the baseline-competitor caveman). This is the framework's most direct evidence that minimization instructions can backfire into deliberation.

### Model Specificity
Claude-class. The clause is a calibration response to observed Claude behavior in the v1 benchmark; the llama3.2 result shows a small model both fails to minimize *and* adds justifying prose (results/2026-06-15-llama3.2-local.md:44-46), a related but distinct latency pathology.

## Layering

### Layer Depth
Meta-interception. It does not catch over-building directly — it catches the *over-application of the ladder interception itself* (the ladder making the agent over-think simplification). It guards interception against turning into a new failure mode.

### Related Interceptions
- `ponytail--attention-director--ladder-as-precode-checklist` (the ladder this clause governs)
- `ponytail--failure-mode-countermeasure--anti-deliberation-reflex-clause` (the same text framed as a measured countermeasure)
- `ponytail--behavioral-guardrail--ship-and-question-never-stall` (the runtime sibling: don't stall waiting for an answer)

### Guards Pattern
Guards the decomposition/elimination-ladder pattern from degenerating into an unbounded optimization search.

### Based On Assumption
A satisficing first-match is nearly always as good as an optimized choice for the laziness objective, and the cost of the search exceeds the value of the marginal improvement. The agent will, absent a stop instruction, treat any rule as license to deliberate.

## Effectiveness

### Evidence of Effectiveness
v2 (which added this clause) cut total wall time 31% vs v1 (results/2026-06-12-caveman-vs-ponytail.md:40) and brought ponytail to parity-or-better with caveman on speed. v3 verdict marks wall time as a ponytail win (:64). This is the clearest "interception fixed a measured regression" case in the framework.

### Potential Weaknesses
"Take the higher one" can conflict with the edge-case-correctness rule (SKILL.md:49) when the higher rung is the flimsier algorithm — the two rules must be reconciled by the agent, with no precedence stated for that specific clash. An agent can also nominally "move on" while having already spent the deliberation tokens in its reasoning trace.

### Comparable Approaches
This is bounded-rationality / satisficing applied to agent design. No KB workflow framework has an analog because they *want* deliberation (planning phases); ponytail uniquely treats deliberation as a cost to suppress.
