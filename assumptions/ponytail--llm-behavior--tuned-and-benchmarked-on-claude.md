# Assumption: Behavior Is Model-Specific — Tuned and Benchmarked on Claude, Does Not Transfer Down

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: background-assumption
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/results/2026-06-15-llama3.2-local.md
- **Lines**: 43-46
- **Quote**:
> **Why this happens:** Ponytail is a prompt-engineering skill calibrated on Claude models, which are specifically trained to follow detailed system instructions. A 3.2B quantised model partially absorbs the ponytail rules and then adds extra prose *justifying* its choices — paying the complexity cost without getting the minimalism benefit.

### Supporting Evidence
- **File**: benchmarks/README.md, Lines 33-41 — median results table is reported across exactly three models: Haiku, Sonnet, Opus. No other model family is benchmarked for the headline claims.
- **File**: benchmarks/behavior.yaml, Lines 15-17 — behavior gates run against `anthropic:messages:claude-opus-4-8`.
- **File**: benchmarks/promptfooconfig.yaml — three Claude models (per framework report).
- **File**: benchmarks/results/2026-06-15-llama3.2-local.md, Lines 66-68 — "The benchmark claims in the README are accurate for the models tested (Haiku, Sonnet, Opus)."

## The Assumption

The framework's behavioral claims are model-family-specific: the ruleset was iteratively *tuned against* Claude models (the v1→v4 evolution was measured on Claude/Cursor harnesses) and is *benchmarked only* on Haiku/Sonnet/Opus. The framework assumes the behavior it produces is a property of the Claude family's instruction-following training, not a universal LLM property — and it documents, rather than hides, that the behavior does not transfer down to a small model.

## Why This Is an Assumption

This is distinct from the host-capability assumption (a strong instruction-follower is *required*): here the point is that the *tuning loop itself* was Claude-specific, so even the rule wording is calibrated to Claude's idiosyncrasies. A different model family — even a capable one — might respond differently to the same prose. The framework could have claimed model-agnostic behavior; instead it scopes its claims to the tested family and treats the llama3.2 non-transfer as confirming evidence. The implicit belief is that prompt-engineering is not portable across model families without re-tuning, and that publishing a single ruleset means publishing a *Claude* ruleset.

## Implications

- All headline metrics carry an implicit "(on Claude)" footnote; the README states this explicitly.
- The framework does not maintain per-model rule variants — it ships one Claude-tuned ruleset to all 13 hosts regardless of underlying model.
- The empirical-refinement process (v1→v4) is a Claude-specific feedback loop; its conclusions may not generalize to other families even at comparable capability.
- This is unusually candid: the framework publishes a negative result that undercuts its own breadth marketing.

## Dependencies and Conflicts

### Depends On
- The host fronts a Claude(-class) model for the claims to hold (overlaps with the strong-instruction-follower assumption)

### Conflicts With
- The "works with 13 agents" breadth claim, which implies model-agnostic portability
- A model-agnostic-prompt-engineering assumption

### Related Patterns
- Empirical-refinement loop (the tuning was on Claude)
- Single-source-of-truth distribution (one ruleset, not per-model variants)

### Related Interceptions
- None directly; this is a scoping/calibration assumption rather than a behavioral interception

### Theory Linkage
- Qualifies the whole theory: ponytail's theory of agent failure/success is validated *for Claude-class models*; the framework does not claim it as a law of all LLMs.
