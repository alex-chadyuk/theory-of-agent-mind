# Assumption: The Agent Is Its Own Antagonist (Agent-Adversarial Is the Dominant Threat)

## Metadata
- **Framework**: Ponytail
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 22-26, 56-57
- **Quote**:
> ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure.
> [...] every paragraph defending a simplification is complexity smuggled back in as prose.

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 39-40 — "The ladder is a reflex, not a research project" — guards against the agent's *own* over-deliberation.
- **File**: AGENTS.md, Lines 26 — "(Yes, this file also applies to agents working on the ponytail repo itself. Especially to them.)" — the agent's over-building tendency is so assumed it must be policed even on the framework's own repo.
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md — every documented regression (prose bloat, deliberation latency) is a *self*-inflicted agent behavior the framework had to counter.
- **File**: skills/ponytail/SKILL.md, Lines 76-92 — even the safety carve-outs guard against the agent's *own* over-correction.

## The Assumption

The framework's entire threat model places the *agent itself* as the primary adversary. The dangers ponytail defends against — over-building, smuggling complexity back as prose, over-deliberating, drifting back to over-building, over-correcting away safety — are all *internally generated* by the agent, not by external attackers, malicious inputs, or hostile environments. The agent's own biases and tendencies are the threat; the entire ruleset is a self-defense apparatus against the agent's natural behavior.

## Why This Is an Assumption

Most threat models center *external* adversaries (prompt injection, malicious users, hostile environments). Ponytail makes the unusual assumption that the most valuable thing to defend against is the agent's own cognition. The meta-line in AGENTS.md ("Especially to them") crystallizes this: agents working on ponytail are assumed *most* susceptible to over-building, so the constraint applies hardest there. A framework not making this assumption would spend its rules on input sanitization or output safety; ponytail spends nearly all of them on suppressing the agent's self-defeating tendencies. The bet is that for everyday coding, the agent's own over-building does more damage than any external threat — that the call is coming from inside the house.

## Implications

- Every interception in the framework targets an agent behavior, not an external input: persistence (anti-drift), reflex clause (anti-deliberation), output cap (anti-prose), carve-outs (anti-over-correction).
- The framework needs continuous re-anchoring *because* the threat is the agent's own gravitational pull back to its default — an internal force, always present.
- Self-review (review/audit/debt) is the agent checking *its own* output for the threat it embodies — a coherent stance only if the agent is the antagonist.
- This is the framework's reason to exist; without the agent-as-antagonist assumption, no constraint would be needed.

## Dependencies and Conflicts

### Depends On
- The over-building assumption (the specific form the internal threat takes)
- The drift-back assumption (the threat is persistent, requiring continuous defense)

### Conflicts With
- External-adversarial threat models (prompt injection, malicious input) — which ponytail's agent ruleset almost entirely omits
- Frameworks treating the agent as a trusted executor needing protection *from* the environment

### Related Patterns
- Persona/identity-framing (an internalized counter-agent)
- All four interception families target internal behaviors

### Related Interceptions
- The persistence clause, reflex clause, output cap, and carve-outs are *all* defenses against the agent itself

### Theory Linkage
- This is the structural core of the theory of agent failure: the failure is endogenous (a bias), so the intervention is a continuously-applied self-constraint, not a perimeter defense.
