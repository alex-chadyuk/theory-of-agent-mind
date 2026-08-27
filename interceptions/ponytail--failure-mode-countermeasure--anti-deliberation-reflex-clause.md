# Interception: Reflex Clause — Anti-Deliberation-Latency Countermeasure

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Deliberation latency — a measured v1 regression where ponytail was *slower* than the competing minimal-code skill because it "deliberated about what not to build," spending wall-clock time and tokens choosing the minimal solution
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 39-40
- **Quote**:
> The ladder is a reflex, not a research project. Two rungs work → take the
> higher one and move on. The first lazy solution that works is the right one.

## The Interception

### Trigger
The agent applying the ladder as an optimization search rather than a fast first-match scan. Always-on whenever the ladder runs.

### Redirect
Treat the ladder as a reflex: first working rung wins, ties go to the higher rung, then move on — no comparison, no research. Bounds the deliberation loop and terminates it.

### Mechanism
Prompt-text reframing the ladder's epistemic status (reflex vs research project) plus an explicit termination instruction ("move on"). This entry is the *measured-countermeasure* framing; the sibling `ponytail--thought--reflex-not-research-project` is the reasoning-trajectory framing. Added in v2 specifically to fix the v1 latency regression.

## Failure Mode Analysis

### What Goes Wrong Without This
v1 measured: ponytail 228s vs caveman 136s because "ponytail deliberated about what not to build" (results/2026-06-12-caveman-vs-ponytail.md:18-23). The minimization instruction backfired into a new latency cost — the framework made the agent over-think the simplification.

### How Common Is This Failure
Empirically observed as a framework-induced regression. Any "minimize" instruction risks converting into a deliberation cost; the framework caught it via benchmarking and patched it in v2.

### Model Specificity
Claude-class — it is a calibration response to observed Claude latency in v1.

## Layering

### Layer Depth
Meta-interception. It counters the *over-application of the ladder interception itself*. Bundled with the ship-and-question rule (the external/interactive anti-latency counterpart) and the output cap in the v2 fix batch.

### Related Interceptions
- `ponytail--thought--reflex-not-research-project` (the reasoning-trajectory view of the same text)
- `ponytail--behavioral-guardrail--ship-and-question-never-stall` (external anti-latency, same v2 batch)
- `ponytail--failure-mode-countermeasure--anti-prose-output-cap` (same v2 batch)
- `ponytail--priority-override--ladder-first-match-take-higher-rung` (the ordering that makes fast satisficing possible)

### Guards Pattern
Guards the decomposition/elimination-ladder pattern from degenerating into an unbounded optimization search.

### Based On Assumption
A satisficing first-match is as good as optimization for the laziness objective; the agent will treat any rule as license to deliberate unless given an explicit stop instruction.

## Effectiveness

### Evidence of Effectiveness
Direct: v2 (added this clause) cut wall time 31% vs v1 (results/2026-06-12-caveman-vs-ponytail.md:40); v3 verdict marks wall time a ponytail win (:64). The clearest latency-regression-fixed case in the framework.

### Potential Weaknesses
"Take the higher one" can conflict with edge-case-correctness (SKILL.md:49) with no stated precedence. The agent can nominally "move on" while having already spent deliberation tokens in its reasoning trace (the visible output is fast but the hidden thinking still deliberated).

### Comparable Approaches
Bounded-rationality / satisficing applied to agent latency. No KB workflow framework has an analog — they *want* deliberation. Ponytail uniquely treats deliberation as a measured cost to suppress.
