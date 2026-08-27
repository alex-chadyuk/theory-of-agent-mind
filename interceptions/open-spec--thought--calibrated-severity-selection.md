# Interception: Calibrated Severity Selection (Verify Heuristic)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Severity inflation — when the LLM is asked to classify findings by severity, it tends to inflate ratings (mark warnings as critical, suggestions as warnings) because severity correlates with perceived rigor and "thoroughness" in training data
- **Delivery Mechanism**: prompt-text (a single calibration line in the verify skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 152, 321
- **Quote**:
> - **False Positives**: When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 147-153 (full Verification Heuristics block, skill body)
- **Quote**:
> **Verification Heuristics**
>
> - **Completeness**: Focus on objective checklist items (checkboxes, requirements list)
> - **Correctness**: Use keyword search, file path analysis, reasonable inference - don't require perfect certainty
> - **Coherence**: Look for glaring inconsistencies, don't nitpick style
> - **False Positives**: When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL
> - **Actionability**: Every issue must have a specific recommendation with file/line references where applicable

The same Verification Heuristics block appears verbatim in the command body at lines 316-322.

## The Interception

### Trigger
Activates whenever the verify skill is in its scoring phase — for each finding, the agent must pick CRITICAL, WARNING, or SUGGESTION. The trigger is the moment of severity assignment, paired with an uncertainty signal (e.g., "I think this scenario isn't covered, but I'm not 100% sure"). Without the heuristic, uncertainty pushes the rating *up* (defensive overclaim); with it, uncertainty pushes the rating *down* (calibration toward false-positive minimization).

### Redirect
Severity-assignment thinking is redirected from "rate this issue at the highest level I can defend" to "rate this issue at the lowest level my evidence supports." The directional bias is explicit and asymmetric: SUGGESTION ← WARNING ← CRITICAL, with uncertainty always nudging leftward.

### Mechanism
Inline prompt text using comparative-preference language (`prefer X over Y`). The mechanism is the explicit *direction* of the preference under uncertainty. The companion lines in the same Heuristics block reinforce calibration norms:
- "don't require perfect certainty" (Correctness) — permits less-than-certain claims at all
- "don't nitpick style" (Coherence) — explicitly admits some categories of finding are out of scope
- "Every issue must have a specific recommendation" (Actionability) — couples severity with cost-of-action

This last coupling is the deepest part of the mechanism: every CRITICAL claim incurs a recommendation cost the agent must pay. Inflation has a price. The framework does not say "don't be wrong" — it says "be wrong in a particular direction."

## Failure Mode Analysis

### What Goes Wrong Without This
Verify reports become noisy. Every uncertain inference fires CRITICAL, the user experiences alarm fatigue, and real CRITICAL issues lose signal value. Worse, since archive is non-blocking on verify (`docs/workflows.md`: "Verify won't block archive, but it surfaces issues"), severity inflation has no enforcement mechanism to push back against — the user sees inflated severity, ignores it, and trains themselves to ignore future verify reports as well.

The deeper failure: the LLM uses severity as a *thoroughness signal*. "I found 7 CRITICAL issues" reads as a more rigorous review than "I found 1 CRITICAL and 2 SUGGESTIONS." Without a counter-signal, the agent optimizes the wrong metric.

### How Common Is This Failure
Severity inflation is a documented pattern in code-review LLMs. It correlates with the model's defensive instinct: "if I miss a critical issue, that's a worse error than if I overclaim one." The framework's explicit reversal (`prefer X over Y` going *down* the severity stack) is a deliberate counter-bias.

### Model Specificity
Stronger in models with safety/compliance fine-tuning, where the cost of a false negative (missed issue) is reinforced as worse than the cost of a false positive. OpenSpec's calibration line tries to neutralize this asymmetry for a domain (code review) where false positives are cheap-but-noisy and the true cost is signal degradation.

## Layering

### Layer Depth
First-order interception against severity inflation. The Actionability line (every issue must have a recommendation) is a meta-layer: it raises the *cost* of any severity claim, which dampens inflation indirectly.

### Related Interceptions
- `open-spec--priority-override--warn-not-block-verify` — the framework architectural choice that *creates* the calibration problem (verify cannot block, so its only value is signal accuracy)
- `open-spec--failure-mode-countermeasure--three-dimension-verify` — the report structure this calibration operates within

### Guards Pattern
Guards the verify-as-honest-signal pattern. The verify skill's value depends entirely on its calibration; if the agent inflates, the user disengages.

### Based On Assumption
- LLMs naturally inflate severity under uncertainty (motivated reasoning toward thoroughness)
- Signal accuracy matters more than coverage in non-blocking review
- The user can be trusted to take SUGGESTIONs seriously if the framework calibrates them honestly

## Effectiveness

### Evidence of Effectiveness
- The line is paired with the Actionability requirement, suggesting the framework knows isolated calibration directives are insufficient — they must come with an action-cost.
- "When uncertain" is explicit: the rule fires only on uncertain cases, not asking the agent to under-rate certain ones. This precision is a calibration signal.
- The companion lines (`don't require perfect certainty`, `don't nitpick style`) define the accepted-uncertainty zone in which the calibration applies.

### Potential Weaknesses
- "Uncertain" is not defined operationally. An agent may declare itself certain about an inflated rating to evade the rule.
- The framework has no mechanism to verify that calibration happened — verify reports are user-facing only, not validated against ground truth.
- A user asking "rate everything strictly" can override the calibration; the rule has no priority-override anchor.

### Comparable Approaches
- **Spec Kit**: `spec-kit--failure-mode-countermeasure--anti-vague-specification.md` addresses a related calibration problem (over-specifying with `[NEEDS CLARIFICATION]` tags) but uses a *limit* (cap on tags) rather than a *direction* (prefer X over Y). OpenSpec's approach is more directional.
- **BMAD**: parallel-review layers use multiple severity gates without calibration directives — relies on inter-reviewer disagreement to surface inflation. OpenSpec achieves similar quality with one reviewer + a calibration heuristic.
- **Claude Code**: no comparable severity-stack interception (Claude Code's review modes are pass/fail, not graded).
