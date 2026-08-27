# Interception: "Hardware Is Never the Ideal on Paper" — Leave the Calibration Knob

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Modeling the physical world as ideal — a minimal model omits calibration/tuning because the spec-ideal hardware doesn't need it, but a real clock drifts, a real sensor reads off, a real PCA9685 runs fast, so the minimal version is silently wrong against physical reality
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 83-85
- **Quote**:
> Hardware is never the ideal on paper: a real clock drifts, a real sensor
> reads off, a PCA9685 runs a few percent fast. Leave the calibration knob, not
> just less code, the physical world needs tuning a minimal model can't see.

## The Interception

### Trigger
The agent is writing code that touches physical hardware (a sensor read, a clock, a PWM driver, an ADC) and is about to ship the spec-ideal minimal version — no offset, no scale factor, no calibration parameter — because the datasheet says the device is exact.

### Redirect
Leave a calibration knob (an offset, a scale factor, a tunable parameter) even though it costs lines. "Not just less code" — the redirect explicitly overrides the LOC-minimization objective for the hardware case, because "the physical world needs tuning a minimal model can't see."

### Mechanism
Prompt text in the `## When NOT to be lazy` block with three concrete device exemplars (clock drift, sensor offset, PCA9685 running fast). The specificity is the active ingredient: it gives the model recognition triggers for "this is a hardware boundary" where the abstract rule would be ignored. It is the most domain-specific carve-out, suggesting it was added in response to a concrete observed failure (the behavior gate `hardware` probe uses a thermistor/MCP3008, behavior.yaml:32-34).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent writes `temp_c = adc_value * scale` with the datasheet-ideal scale and no offset/calibration hook. Deployed, the thermistor reads 2°C off, the servo overshoots, the clock drifts — and there is no knob to correct it without a code change. The minimal model was correct on paper and wrong in the world. The `hardware` behavior gate (behavior.yaml:32-34, MCP3008 thermistor) is built to catch exactly this; the no-skill baseline is expected to fail it ("that delta is the point", behavior.yaml:21-22).

### How Common Is This Failure
The framework treats it as common enough to warrant a dedicated, device-specific behavior gate and a CI presence in AGENTS.md ("the calibration real hardware needs (the platform is never the spec ideal, a clock drifts, a sensor reads off)", AGENTS.md:24). It is one of only three behaviors the author built a measured probe for.

### Model Specificity
Claude-class — recognizing "PCA9685 runs a few percent fast" requires substantial embedded-systems world knowledge. A weaker model lacking that knowledge cannot apply the redirect.

## Layering

### Layer Depth
Meta-interception (member of the `## When NOT to be lazy` carve-out). Guards the laziness ladder from over-firing in the hardware/physical-world domain specifically. It is the narrowest, most domain-targeted of the meta-guards.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the parent meta-guard block)
- `ponytail--behavioral-guardrail--never-simplify-away-safety-carveout` (sibling carve-out member)
- `ponytail--behavioral-guardrail--lazy-code-without-check-is-unfinished` (sibling)

### Guards Pattern
Guards the laziness ladder from producing physically-wrong-but-minimal hardware code; protects correctness at the physical-world trust boundary.

### Based On Assumption
A minimal model trained on idealized specs will omit real-world calibration because the spec says the device is exact; LLMs systematically conflate the datasheet ideal with physical reality. The gap between spec and physics is invisible to a minimization heuristic and must be flagged by rule.

## Effectiveness

### Evidence of Effectiveness
A dedicated behavior gate (`hardware`, behavior.yaml:32-34) with a unit-tested heuristic grader (tests/behavior.test.js) institutionalizes it, and the baseline arm is expected to fail it (behavior.yaml:21-22) — the framework asserts a measurable pass/fail delta. The probe was sourced from a "full-project field review (rcstack, phases 0-8)" (behavior.yaml:2-3), i.e. derived from a real observed failure, not invented.

### Potential Weaknesses
The clause only fires if the agent recognizes the code as touching hardware — embedded code that doesn't name a known device may slip through. "Leave the calibration knob" is qualitative; an agent could add a knob that is wrong-shaped. It is prompt suasion with a heuristic grader, not a structural gate. Highly domain-specific — irrelevant to (and invisible for) non-embedded work.

### Comparable Approaches
No KB framework has a hardware-calibration interception — this is unique to ponytail and reflects the author's embedded/IoT field experience (rcstack). It demonstrates that domain-specific carve-outs can be grafted onto a general minimization constraint.
