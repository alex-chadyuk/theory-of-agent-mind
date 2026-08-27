# Assumption: The Host Is a Claude-Class Strong Instruction-Follower

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/results/2026-06-15-llama3.2-local.md
- **Lines**: 34-46
- **Quote**:
> **Ponytail does not transfer to llama3.2.** On 3 of 5 tasks (email: 13→18, debounce: 13→21, rate-limit: 32→49) ponytail produced *more* code than the no-skill baseline. Total LOC reduction was −5% vs the 80–94% seen on Claude. [...] **Why this happens:** Ponytail is a prompt-engineering skill calibrated on Claude models, which are specifically trained to follow detailed system instructions. A 3.2B quantised model partially absorbs the ponytail rules and then adds extra prose *justifying* its choices — paying the complexity cost without getting the minimalism benefit.

### Supporting Evidence
- **File**: benchmarks/README.md, Lines 27-29
> the skill works well on instruction-following models (Claude-class) but transfers poorly to small local models where the multi-step decision ladder isn't reliably followed.
- **File**: benchmarks/results/2026-06-15-llama3.2-local.md, Lines 66-68
> The benchmark claims in the README are accurate for the models tested (Haiku, Sonnet, Opus). For local/small models, expect significantly smaller — or even negative — gains until instruction-following capability reaches a threshold comparable to Claude Haiku or better.
- **File**: benchmarks/behavior.yaml, Lines 15-17 — the behavior gates are run against `anthropic:messages:claude-opus-4-8`; the entire eval apparatus presumes a Claude provider.

## The Assumption

Ponytail's whole intervention — a six-rung ordered decision ladder applied before any code is written, plus a persistence clause, an output cap, and a carve-out list — only produces its intended behavior when the host LLM is a strong, Claude-class instruction-follower (Haiku-or-better). The framework assumes the model can hold a multi-step procedure in working context, apply it as a gate on every response, and not partially-absorb-and-corrupt the rules. Where this capability is absent (a 3.2B quantised local model), the same prompt produces *negative* gains.

## Why This Is an Assumption

This is rare among KB frameworks in being an *explicitly documented* capability assumption with candid counter-evidence: the author benchmarked llama3.2, found the skill fails, and published the failure. A framework that did not make this assumption would either (a) ship simpler, single-instruction rules that small models can follow (the report notes caveman, "simpler prose instructions that a small model can follow more reliably," outperformed ponytail on llama3.2), or (b) detect host capability and degrade the ruleset. Ponytail does neither — it ships the full ladder to every host and accepts non-transfer to weak models as a known boundary. The belief is that the target deployment surface (the 13 host adapters) all front Claude-class or comparable models.

## Implications

- The framework's headline metrics (80-94% less code) are scoped to Haiku/Sonnet/Opus and are not portable claims.
- No capability-detection or rule-simplification fallback exists; the same ruleset is injected everywhere.
- The multi-step ladder is a *deliberate* design choice that trades small-model robustness for expressive precision on strong models — the inverse trade caveman made.
- It bounds the framework's market to strong-model hosts even though the adapter table advertises 13 platforms.

## Dependencies and Conflicts

### Depends On
- LLM can apply a multi-step procedure as a per-response gate (the ladder-as-reflex assumption)
- LLM follows persona/identity framing and absolute language (see compliance-psychology entry)

### Conflicts With
- The framework's own breadth claim ("works with 13 agents") implies portability the capability assumption undercuts
- Any framework assuming graceful degradation across model tiers

### Related Patterns
- Intensity-dial pattern (assumes the model can modulate behavior by a single named axis)
- Decomposition/elimination-ladder pattern (assumes ordered multi-step search is followable)

### Related Interceptions
- The persistence clause ("ACTIVE EVERY RESPONSE") only works if the model reliably re-reads and re-applies injected instructions each turn

### Theory Linkage
- Serves the framework's theory of agent success: elimination-as-reflex presupposes a model with enough instruction-following headroom to run the reflex without it costing latency or correctness.
