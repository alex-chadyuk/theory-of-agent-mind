# Interception: "Ship the Lazy Version and Question It in the Same Response — Never Stall"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Clarification stall — facing a complex/ambiguous request, the agent stops and asks "do you actually need X?" before producing anything, blocking on an answer it could have defaulted, wasting a round-trip
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 48
- **Quote**:
> - Complex request? Ship the lazy version and question it in the same response, "Did X; Y covers it. Need full X? Say so." Never stall on an answer you can default.

## The Interception

### Trigger
A complex or ambiguous request where the agent is tempted to ask a clarifying question *first* and wait. Specifically the reasoning move "I should confirm scope before I build."

### Redirect
Act and ask in the *same* response: ship the lazy default now, and pose the scope question alongside it ("Did X; Y covers it. Need full X? Say so."). The redirect converts a blocking question into a non-blocking one — the user gets working code immediately and can escalate if the default was wrong. "Never stall on an answer you can default" is the absolute clause.

### Mechanism
Prompt text providing both the rule and a fill-in-the-blank template (`Did X; Y covers it. Need full X? Say so.`). The template is the active ingredient: it gives the model a concrete output shape that bundles delivery + question, making the combined response easier to emit than a bare question. Compressed into AGENTS.md:20 and the hook fallback ("Ship the lazy version and question the complex request in the same response — never stall", ponytail-instructions.js:55-56).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent responds to "add caching" with "Do you want an in-memory cache, Redis, a TTL, eviction policy…?" and produces nothing. The user must answer before any progress. This is the latency failure mode's interactive cousin — instead of over-deliberating internally (the reflex-clause failure), the agent over-deliberates *out loud* by stalling on the user. v1's latency problem (results/2026-06-12-caveman-vs-ponytail.md:23) was the internal version; this rule addresses the external version, added in v2 alongside the reflex clause (:31-32).

### How Common Is This Failure
Common LLM behavior — models are trained to ask clarifying questions, and a minimization persona makes them *more* likely to ask "do you really need this?" The framework treats it as frequent enough to give a templated counter. Listed in core Rules and all compressed copies.

### Model Specificity
Claude-class. Strong instruction-followers will adopt the act-and-ask register; the template helps weaker ones.

## Layering

### Layer Depth
First-order on the interaction pattern, but tightly coupled to the reflex clause (both are anti-latency, added together in v2). It is the *external/interactive* counterpart to the *internal/deliberative* reflex-not-research interception.

### Related Interceptions
- `ponytail--thought--reflex-not-research-project` (the internal-deliberation counterpart, same v2 anti-latency batch)
- `ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing` (the follow-up: question once, then comply — don't re-ask)
- `ponytail--failure-mode-countermeasure--anti-deliberation-reflex-clause`

### Guards Pattern
Guards the ship-and-question pattern (a named ponytail pattern, ponytail.md:202) — ensures questioning never blocks delivery.

### Based On Assumption
An ambiguous spec usually has a sensible lazy default; blocking on clarification costs a round-trip that is more expensive than shipping the default and letting the user escalate. The agent should default-then-offer, not ask-then-wait. The user is trusted to escalate when the default is wrong.

## Effectiveness

### Evidence of Effectiveness
Added in v2 as part of the anti-latency batch that cut wall time 31% vs v1 (results/2026-06-12-caveman-vs-ponytail.md:31-32, :40). Not isolated from the reflex clause in the metrics, so its individual contribution is bundled. The template appears verbatim in the ladder examples and intensity table (SKILL.md:69, ultra: "challenge the rest of the requirement in the same breath").

### Potential Weaknesses
Defaulting on a genuinely consequential ambiguity (e.g., a destructive operation's scope) could ship the wrong thing — the rule says "an answer you can default," but the agent decides what is defaultable, and may mis-judge a case where stalling was correct. No structural guard distinguishes safe-to-default from must-ask.

### Comparable Approaches
The polar opposite of AI-SDLC's Definition-of-Ready gate, which *requires* clarification refusal until the spec is ready (`dor-gate-needs-clarification-refusal`). Ponytail explicitly forbids that stall and defaults instead — a direct philosophical contrast between an expand-and-gate framework and a ship-and-default one.
