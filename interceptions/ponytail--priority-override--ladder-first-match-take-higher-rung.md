# Interception: Ladder Internal Precedence — "Stop at the First Rung That Holds" / Take the Higher Rung

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: priority-override
- **Target Failure Mode**: Indeterminate solution selection within the ladder — multiple rungs could satisfy a request, and without an ordering rule the agent has no principled way to choose, risking either picking a lower (more code) rung or dithering between rungs
- **Delivery Mechanism**: prompt-text (structural ordering of the ladder)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 30, 39-40
- **Quote**:
> Stop at the first rung that holds:
> [...]
> The ladder is a reflex, not a research project. Two rungs work → take the
> higher one and move on. The first lazy solution that works is the right one.

## The Interception

### Trigger
The agent is applying the ladder and finds that more than one rung could solve the problem (e.g. both stdlib and a one-liner work). Fires at the rung-selection step.

### Redirect
Apply two ordering rules: (1) scan top-down and stop at the *first* rung that holds (first-match, not best-match); (2) if two rungs both work, take the *higher* (lazier, lower-numbered) one. The higher rung is defined as more YAGNI-aligned (rung 1 = does it need to exist > rung 6 = minimum code). The redirect makes selection deterministic and biased toward maximal laziness.

### Mechanism
Prompt text embedding precedence into the ladder's structure itself: the numbered ordering *is* the priority scheme, and "stop at the first rung" + "take the higher one" are the tie-break rules. This is intra-rule precedence — the ladder resolves its own internal conflicts by ordinal position, no external arbiter needed.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent finds stdlib works *and* a one-liner works *and* writing minimum code works, and either (a) picks the heaviest option (defeating laziness), or (b) compares all three (the deliberation-latency failure), or (c) produces an inconsistent choice across similar requests. The ordering rule prevents all three by making "highest working rung" the deterministic answer.

### How Common Is This Failure
Inherent to any multi-rung decision procedure — selection ambiguity is structural. The framework treats it as worth two explicit clauses (first-match + take-higher), placed adjacent to the ladder.

### Model Specificity
Claude-class. The "take the higher one and move on" clause was added in v2 partly as an anti-latency measure (see reflex-not-research entry); a small model may still dither.

## Layering

### Layer Depth
First-order, intra-rule. It is the ladder's own precedence logic. It enables the reflex-clause meta-interception (which prevents the *selection process* from becoming a research project) — the ordering makes fast satisficing possible.

### Related Interceptions
- `ponytail--thought--reflex-not-research-project` (the meta-guard that keeps this selection fast)
- `ponytail--attention-director--ladder-as-precode-checklist` (the ladder this orders)
- `ponytail--behavioral-guardrail--edge-case-correct-not-flimsier-algorithm` (the competing tiebreak when same-size options differ in robustness — a precedence the framework does *not* fully reconcile against "take the higher rung")

### Guards Pattern
Guards the decomposition/elimination-ladder pattern by giving it deterministic internal selection.

### Based On Assumption
A first-match, take-the-higher-rung policy nearly always yields the laziest acceptable solution, and the cost of seeking a globally optimal rung exceeds the benefit. Deterministic ordering prevents both heaviness and dithering.

## Effectiveness

### Evidence of Effectiveness
The ladder's first-match-stop structure produces the dramatic LOC reductions in the benchmarks (v4 at 34% of Caveman's size, results/2026-06-12-v4-hardening-vs-caveman.md:43) — the consistency of always taking the highest working rung is what yields the line savings. "Take the higher one and move on" is bundled with the v2 latency fix (results/2026-06-12-caveman-vs-ponytail.md:31-32, −31% wall time).

### Potential Weaknesses
"Take the higher rung" can conflict with "take the edge-case-correct option" (SKILL.md:49) when the higher rung is the flimsier one — the framework states both rules but no precedence *between* them, leaving the agent to reconcile. "First rung that holds" depends on the agent correctly judging that a rung "holds" (works), which a naive implementation may misjudge.

### Comparable Approaches
This is a satisficing first-fit selection policy. Distinct from optimization-based planners; ponytail deliberately chooses first-fit over best-fit to bound cost — the inverse of frameworks that add comparison/design phases.
