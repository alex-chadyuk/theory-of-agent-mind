# Interception: "Lazy Means Writing Less Code, Not Picking the Flimsier Algorithm"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Economizing on correctness — when two equal-size options exist, the agent picks the one that is shorter-feeling but wrong on edge cases, mistaking "lazy" for "use the flimsier algorithm"
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 49
- **Quote**:
> - Two stdlib options, same size? Take the one that's correct on edge cases. Lazy means writing less code, not picking the flimsier algorithm.

## The Interception

### Trigger
The agent faces two same-size implementation choices and is about to pick by superficial brevity/simplicity, where one option is robust on edge cases and the other is flimsy. Fires at the algorithm-selection step, not the build-vs-skip step.

### Redirect
When size is equal, correctness on edge cases is the tiebreaker. The redirect explicitly redefines "lazy": it means *fewer lines*, never *weaker logic*. The robust option wins when the line count is a wash.

### Mechanism
Prompt text that disambiguates the laziness objective itself. Its function is to *protect the LOC metric from being gamed by quality erosion* — it prevents the agent from satisfying "fewest lines" by silently downgrading correctness. The invariant `flimsier algorithm` is canaried in CI (check-rule-copies.js:45), marking it load-bearing. Added in v4 hardening as the "robust variant rule" (results/2026-06-12-v4-hardening-vs-caveman.md:21-22).

## Failure Mode Analysis

### What Goes Wrong Without This
Given two same-length ways to parse/sort/dedupe, the agent picks the one that breaks on empty input, unicode, ties, or overflow — because under a "be lazy" mandate the flimsier one *feels* more aligned with the spirit of the constraint. Result: minimal *and* subtly broken. The v4 residual documents the surviving tendency: task A's "spike stats still use observed-hours-only mean+3σ rather than a leave-one-out/imputed baseline… The 5.3 rule softened but did not eliminate the naive-algorithm tendency" (results/2026-06-12-v4-hardening-vs-caveman.md:117-120).

### How Common Is This Failure
Common enough to add as a v4 hardening rule and canary in CI. The residual note proves it is a *persistent* tendency the rule only partially corrects — strong evidence it is a real, frequent LLM behavior under minimization pressure.

### Model Specificity
Claude-class — and notably, even on the target model the rule only "softened but did not eliminate" the tendency (results/2026-06-12-v4-hardening-vs-caveman.md:119), making this one of the few interceptions the author admits is incompletely effective.

## Layering

### Layer Depth
Meta-interception (quality-guard variant). It does not catch over-building; it guards the *laziness metric* (fewest lines) from being satisfied by degraded correctness. Parallel to "boring over clever" (which guards the metric from illegibility) — both protect the *quality* of the economizing, not its quantity.

### Related Interceptions
- `ponytail--thought--boring-over-clever-3am-test` (sibling quality-guard: protects metric from cleverness)
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the broader meta-guard family)
- `ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished` (added in the same v4 hardening batch)

### Guards Pattern
Guards the "shortest working diff wins" / LOC-minimization objective from being achieved by selecting weaker algorithms.

### Based On Assumption
A minimization-instructed LLM will conflate "less code" with "simpler logic" and pick flimsy algorithms; the objective must be explicitly re-stated as line-count, with correctness held constant. The agent does not reliably hold correctness fixed while minimizing.

## Effectiveness

### Evidence of Effectiveness
Mixed and unusually candid. Added in v4; the v4 probes stayed 8/8 + 6/6 (no correctness regression, results/2026-06-12-v4-hardening-vs-caveman.md:60-68). But the author documents a *residual failure* (task A naive stats persisted) and the rule "softened but did not eliminate" the tendency (:117-120) — the framework's most honest admission of an interception's limits.

### Potential Weaknesses
Only fires "when two options are the same size" — if the robust option is even slightly longer, the rule is silent and the laziness ladder may prefer the flimsy shorter one. "Correct on edge cases" requires the agent to *know* the edge cases, which is the very knowledge a naive implementation lacks. Documented to be incompletely effective even on-target.

### Comparable Approaches
No KB workflow framework needs this — they don't optimize for fewer lines, so they don't risk trading correctness for brevity. It is specific to ponytail's minimization objective and is best understood as a self-inflicted-risk countermeasure.
