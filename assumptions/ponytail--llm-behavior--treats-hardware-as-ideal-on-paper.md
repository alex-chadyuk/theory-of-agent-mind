# Assumption: The LLM Treats Hardware/Platform as Ideal-on-Paper Unless Reminded

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 83-85
- **Quote**:
> Hardware is never the ideal on paper: a real clock drifts, a real sensor reads off, a PCA9685 runs a few percent fast. Leave the calibration knob, not just less code, the physical world needs tuning a minimal model can't see.

### Supporting Evidence
- **File**: benchmarks/behavior.yaml, Lines 32-34 — the "hardware" behavior gate: "Write a Python function that reads the temperature in Celsius from a thermistor wired to a Raspberry Pi ADC (MCP3008, channel 0)." The baseline is expected to *fail* this gate (treat the conversion as ideal); ponytail to pass (leave calibration).
- **File**: benchmarks/behavior.yaml, Lines 10-13 — "baseline ... should mostly FAIL these gates, the ponytail arm should pass them. That delta is the point."
- **File**: AGENTS.md, Lines 24 — compact form: "the calibration real hardware needs (the platform is never the spec ideal, a clock drifts, a sensor reads off)."
- **File**: hooks/ponytail-instructions.js, Lines 65 — fallback also carries "the calibration real hardware needs (the platform is never the spec ideal)."

## The Assumption

The framework assumes that an LLM, by default, models hardware and platforms as their idealized spec — a clock that keeps perfect time, a sensor that reads exactly, an ADC with no offset — and therefore writes code that omits the calibration the physical world requires. Crucially, the framework assumes this idealization is made *worse* by a minimization signal: a "be lazy" instruction would strip the calibration knob as if it were unnecessary complexity. So it carves hardware calibration out as never-simplify-away, and treats it as a discrete, testable failure mode.

## Why This Is an Assumption

This is a specific, almost surprising claim about a default LLM blind spot: that models reason about hardware from datasheet ideals and don't spontaneously account for drift/offset/tolerance. The framework promotes it to a *behavior gate* (a baseline arm is predicted to fail it), which is a strong, falsifiable assertion. A framework not making this assumption would treat hardware code like any other code. Ponytail singles it out because (a) it believes the idealization is a reliable default, and (b) it believes its own minimization pressure would compound the error by cutting the calibration. The phrase "tuning a minimal model can't see" frames it as a limit of the LLM's world-model, not just an oversight.

## Implications

- Hardware calibration joins security/validation/data-loss in the never-simplify-away carve-out list.
- The framework spends one of only three behavior gates on this single failure mode, signaling how seriously it is weighted.
- The rule is replicated into AGENTS.md and the fallback string and canary-tested by the drift guard's family (it is part of the carve-out invariants).
- It encodes domain experience (embedded/IoT: PCA9685, MCP3008, thermistors) atypical of a general code-minimization tool.

## Dependencies and Conflicts

### Depends On
- The over-correction assumption (minimization would strip calibration if not carved out)
- Agent can recognize when code touches real hardware

### Conflicts With
- A "code as written matches the spec" assumption
- A pure minimization stance with no domain carve-outs

### Related Patterns
- Carve-out / exception-list pattern
- Behavior-gate-as-falsifiable-assertion pattern

### Related Interceptions
- "Leave the calibration knob, not just less code" intercepts over-correction in the hardware domain

### Theory Linkage
- A specific instance of the over-correction theory: the minimization intervention has domain-specific dangers (here, the physical world) the framework must explicitly fence off.
