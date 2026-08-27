# Pattern: Ship-and-Question in One Response

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: escalation (anti-stall) / incremental-delivery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 48
- **Quote**:
> Complex request? Ship the lazy version and question it in the same response, "Did X; Y covers it. Need full X? Say so." Never stall on an answer you can default.

### Additional Occurrences
- **SKILL.md:69** (ultra) — "Ship the one-liner and challenge the rest of the requirement in the same breath."
- **AGENTS.md:20** — the compact form: "Question complex requests: 'Do you actually need X, or does Y cover it?'"
- **hooks/ponytail-instructions.js:56** — fallback preserves: "Ship the lazy version and question the complex request in the same response — never stall."
- **benchmarks/results/2026-06-12-caveman-vs-ponytail.md:30-32** — origin: v2 added the "ship-and-question rule (never stall on 'do you need X?')" in response to the v1 deliberation-latency regression.

## Pattern Description

When faced with a complex or ambiguous request, the agent does **both** in a single response: it ships the minimal version that probably covers the need, *and* it surfaces the question about whether the fuller version is actually required — using the fixed shape "Did X; Y covers it. Need full X? Say so." It does not ask first and wait; it does not silently build the full thing; it acts on the minimal default while making the escalation path one user-sentence away.

This is an anti-stall escalation pattern. The conventional move under ambiguity is to pause and ask a clarifying question (blocking the user round-trip). Ponytail inverts this: act on the lazy default *now*, and make the question non-blocking by attaching it to the delivered work. The user can ratify the default (say nothing) or escalate (say "yes, full version") — but in either case the agent has already delivered something runnable.

## Underlying Theory

Two beliefs combine. First, **clarifying questions are a cost the lazy default can usually avoid**: most ambiguity resolves to "the minimal version was fine," so stopping to ask wastes a round-trip on a question that didn't need asking. Second, and empirically grounded: an agent told to minimize will **over-deliberate before acting** — the v1 benchmark showed ponytail was slower than baseline because it "deliberated about what not to build." Stalling on "do you need X?" is the deliberation regression in behavioral form.

The pattern amplifies throughput by collapsing the act/ask cycle into one turn. It assumes the *cost of being wrong* (user has to say "actually, full version") is lower than the *cost of always asking* (a blocking round-trip on every complex request, most of which would have been fine with the default). The escalation path is preserved (the question is still posed) but it is made cheap and non-blocking. This is the behavioral counterpart of the cognitive "reflex-not-research" clause: don't pause to research or to ask — default and move, but keep the door open.

## Mechanism

### Structure
```
on complex/ambiguous request:
    build the lazy/minimal version  (act)
    in the SAME response, surface: "Did X; Y covers it. Need full X? Say so."  (question)
    do NOT block waiting for an answer
on next turn:
    user silent / ratifies → keep lazy version
    user escalates ("need full X") → build it, no re-arguing (SKILL.md:80-81)
```

### Enforcement
- Prose rule, re-injected per session/turn; preserved in fallback.
- The `ultra` level strengthens it (challenge the requirement, not just offer the upgrade).
- No hook enforces it; relies on the model executing the act-and-ask shape.

### Variations
- **lite** (SKILL.md:67): inverts toward asking — "Build what's asked, but name the lazier alternative in one line. User picks." Here the *user* chooses rather than the agent defaulting; the question leads and the act follows the user.
- **full**: ship-and-question (act leads, question attached).
- **ultra**: ship-and-challenge (act leads, requirement is contested in the same breath).

## Cross-References

### Relies On Assumptions
- Most ambiguous requests resolve to "the minimal version was fine," so defaulting beats asking.
- A non-blocking question attached to delivered work is cheaper than a blocking clarification.
- The user will escalate explicitly when the default is insufficient (and the agent will then comply without re-arguing).

### Protected By Interceptions
- "Never stall on an answer you can default" (SKILL.md:48) is the interception that forbids the blocking-ask alternative.
- "User insists → build it, no re-arguing" (SKILL.md:80-81) guards the escalation path so the agent doesn't litigate the user's override.

### Composes With Patterns
- `ponytail--cognitive--reflex-not-research-bounded-deliberation` (the cognitive root: don't deliberate, default)
- `ponytail--behavioral--code-first-explanation-capped-output` (the question is one of the ≤3 lines)
- `ponytail--cognitive--default-to-constraint-under-uncertainty` (ambiguity defaults to the lazy version)

- **prd-taskmaster** `prd-taskmaster--cognitive--smart-defaults-with-assumption-documentation.md` — proceed on a documented default rather than blocking. Strong analog, but ponytail attaches the question to *shipped code*, not a document.
- **Spec Kit** (`spec-kit--economic--bounded-questioning-as-cost-control.md`) bounds *how many* clarifying questions to ask. Ponytail's distinctive move is to make the question *non-blocking* — ship value first, ask second, in one response — converting a would-be blocking clarification into a free rider on a delivered result.
- Contrast: **ai-sdlc** `ai-sdlc--behavioral--escalate-on-doubt-default.md` and **superpowers** `superpowers--cognitive--uncertainty-escalation.md` resolve doubt by *halting/escalating*; ponytail resolves it by *acting-then-offering-escalation*. This is a sharp behavioral divergence worth noting.

### Theory Linkage
Serves the **economy-of-output theory** at the interaction level: a clarifying round-trip is overhead, and the lazy default plus a cheap escalation path eliminates it in the common case. Also serves a **throughput/latency theory** (the v1 regression that motivated it was about wall-clock latency from stalling).

## Economic Attributes
- **Cost Tier**: low — saves a round-trip in the common case.
- **When to Skip**: in `lite` mode the agent defers the choice to the user instead; when the request is unambiguous there is nothing to question.
- **Tradeoff**: gains throughput and avoids needless clarifications; risks shipping the wrong scope when the default is wrong (mitigated cheaply by the attached question and the no-re-arguing escalation).
