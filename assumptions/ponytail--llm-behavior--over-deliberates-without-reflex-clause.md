# Assumption: The LLM Over-Deliberates About What Not to Build Unless Told "Reflex, Not Research"

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 39-40
- **Quote**:
> The ladder is a reflex, not a research project. Two rungs work → take the higher one and move on. The first lazy solution that works is the right one.

### Supporting Evidence
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 25 — the v1 finding that drove this rule: "Speed: caveman 136s vs ponytail 228s — ponytail deliberated about what not to build."
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 28-30 — v2 fix explicitly lists "ladder-is-a-reflex clause (anti-deliberation)."
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 40 — v2 cut total latency −70s (−31%) vs v1 after adding the clause.
- **File**: skills/ponytail/SKILL.md, Lines 48 — "Never stall on an answer you can default" (the anti-stall complement).

## The Assumption

Giving an LLM a multi-step decision procedure (the ladder) creates a *new* failure mode: the model treats the procedure as a research project, deliberating at length over which rung applies, exploring alternatives, and weighing trade-offs — burning latency and tokens to decide what *not* to build. The framework assumes this over-deliberation is the default response to being handed a decision ladder, and must be explicitly suppressed by reframing the ladder as a fast reflex ("take the higher one and move on," "the first lazy solution that works is the right one").

## Why This Is an Assumption

This is a second-order, empirically-discovered assumption: the v1 ladder *worked* on code size but made the agent *slower* than the unconstrained baseline because it over-thought the simplification. The non-obvious insight is that a tool meant to reduce effort can increase effort if the model applies it studiously. A framework unaware of this would add the ladder and stop, accepting the latency cost as the price of minimalism. Ponytail instead identified that the deliberation cost can exceed the benefit and added a meta-instruction to bound it. The bet is that "stop at the first rung that holds, don't optimize the choice" produces nearly-as-good decisions far faster.

## Implications

- The ladder is explicitly framed as *ordered first-match with early stop*, not exhaustive search — the agent must not compare all rungs.
- Latency is a tracked success metric; the framework treats over-deliberation as a measurable regression, not a virtue.
- This tensions against the recognize-equivalents assumption (which needs the agent to *know* the right rung) — resolved by trusting recall over research.
- The anti-stall rule ("Never stall on an answer you can default") is the same intuition applied to clarifying questions: don't deliberate, ship-and-question.

## Dependencies and Conflicts

### Depends On
- Agent already knows platform equivalents (so it can stop fast without researching)
- The first-found solution is usually good enough (the laziness premise)

### Conflicts With
- The recognize-equivalents assumption's need for accurate rung selection (resolved by recall-over-research)
- A "deliberate carefully before acting" stance common in safety-oriented frameworks

### Related Patterns
- Reflex-not-research (bounded deliberation) pattern
- Decomposition/elimination-ladder with early-stop

### Related Interceptions
- "reflex, not a research project... move on" is an anti-deliberation meta-interception on the framework's own ladder
- "Never stall on an answer you can default" is the anti-stall interception

### Theory Linkage
- Refines the success theory: elimination must be a *reflex*; deliberation about elimination is itself a cost the framework must suppress.
