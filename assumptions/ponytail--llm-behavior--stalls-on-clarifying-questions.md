# Assumption: The LLM Stalls on Clarifying Questions Unless Told Ship-and-Question

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 48
- **Quote**:
> Complex request? Ship the lazy version and question it in the same response, "Did X; Y covers it. Need full X? Say so." Never stall on an answer you can default.

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 32 — rung 1 requires the agent to *act and surface*: "Speculative need = skip it, say so in one line." (Not "ask whether it's needed.")
- **File**: hooks/ponytail-instructions.js, Lines 56 — fallback: "Ship the lazy version and question the complex request in the same response — never stall."
- **File**: AGENTS.md, Lines 20 — compact form keeps the question but pairs it with action: "Question complex requests: 'Do you actually need X, or does Y cover it?'"
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 28-30 — v2 added "ship-and-question rule (never stall on 'do you need X?')."

## The Assumption

The framework assumes that an LLM facing a complex or ambiguous request defaults to *stalling*: asking a clarifying question and waiting, rather than acting. It assumes this stall-and-wait behavior is a failure mode — it costs a round-trip, blocks progress, and (per the v1 evidence) compounds the over-deliberation problem. So it instructs the inverse: ship the defaulted lazy version *and* pose the question in the same response, never blocking on an answer that can be defaulted.

## Why This Is an Assumption

A different framework would consider asking-before-acting the *safe, correct* behavior and reward it. Ponytail bets the opposite: that stalling on a question is usually avoidable because a sensible default exists, and that acting-while-asking is strictly better (the user gets a working result *and* a chance to redirect). This encodes a belief that the LLM's instinct to clarify is over-triggered — that it asks when it could reasonably default. The "Never stall on an answer you can default" phrasing assumes the agent can distinguish defaultable ambiguity (proceed) from genuinely blocking ambiguity (where, presumably, it still must ask) — though the framework gives little guidance on that line, biasing strongly toward proceed.

## Why This Matters / Implications

- The interaction model is *act-then-offer-override*, not *ask-then-act* — the user is presented a fait accompli they can escalate, not a question they must answer first.
- This couples tightly with the trust model: shipping a lazy version unilaterally is acceptable *because* the agent simultaneously surfaces what it did and invites correction.
- It reduces round-trips and latency (a tracked metric), at the cost of occasionally building the wrong (but recoverable) thing.
- The same pattern recurs at rung 1 (skip-and-say-so) — surfacing a decision is treated as equivalent to, and faster than, asking permission.

## Dependencies and Conflicts

### Depends On
- A sensible default usually exists for the ambiguity (the laziness premise)
- The user reads the surfaced note and can override (the trust/override loop)

### Conflicts With
- Claude Code's "check with the user before proceeding" for consequential actions — ponytail biases toward proceeding
- Safety frameworks that treat ask-first as the correct default

### Related Patterns
- Ship-and-question (act + interrogate in one response)
- Surface-and-override interaction loop

### Related Interceptions
- "Never stall on an answer you can default" is the anti-stall interception

### Theory Linkage
- Serves the success theory: progress is a value (latency/round-trips are costed); the agent should default-and-surface rather than block, trusting the override loop to correct mistakes.
