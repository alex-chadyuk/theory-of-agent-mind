# Pattern: Default-to-Constraint Under Uncertainty

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling / metacognition (self-monitoring)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 22-26
- **Quote**:
> ## Persistence
>
> ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if
> unsure. Off only: "stop ponytail" / "normal mode". Default: **full**.

### Additional Occurrences
- **AGENTS.md:24** — the "not lazy about" list ends "anything explicitly requested" — under ambiguity about whether something was requested, the constraint stays on unless the user explicitly asked.
- **hooks/ponytail-instructions.js:43** — fallback ruleset preserves: "ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure."
- **SKILL.md:48** — "Never stall on an answer you can default." — the same bias toward defaulting applied to answers, not just mode.
- **hooks/ponytail-config.js:16,77** — `DEFAULT_MODE = 'full'`; resolution falls through to `full` whenever env/config are absent — the *system-level* expression of the same default-to-constraint bias.

## Pattern Description

When the agent is uncertain whether the constraint should apply, the framework resolves the ambiguity toward **keeping the constraint on**. "Still active if unsure" is an explicit tie-break rule for the agent's self-monitoring: drift, doubt, and ambiguity all default to *more* constraint, not less. The only thing that turns ponytail off is an explicit, unambiguous user signal ("stop ponytail" / "normal mode").

This is a metacognitive self-monitoring rule: the agent must continuously check "am I still in ponytail mode?" and, lacking a clear negative answer, conclude "yes." The pattern is mirrored at the system level — the config resolver defaults to `full` when no override is found — so the *same* asymmetry (absence of a signal → constraint on) holds whether the question is "what mode am I in?" (resolved by code) or "should I still be lazy right now?" (resolved by the agent's judgment).

The corollary at SKILL.md:48 generalizes the bias: faced with an answerable-by-default question, the agent should default rather than stall. Uncertainty resolves toward action-under-constraint, never toward pausing or relaxing.

## Underlying Theory

The belief is that constraints **drift off** during a session. An always-on behavioral mode is fragile: as the conversation accumulates, the agent's adherence to an injected persona decays (attention dilutes, later instructions compete, the agent reverts to its default over-building gradient). If "unsure" defaulted to *off*, every moment of ambiguity would be a leak point, and the cumulative effect would be silent reversion to the unconstrained baseline.

By making the constraint **sticky under uncertainty**, the framework converts drift from a slow leak into a no-op: ambiguity costs nothing because the default holds. This amplifies the persistence of the persona without requiring a hard enforcement mechanism — it is a prompt-level ratchet. The system-level default (`full`) encodes the same theory: the safe failure mode is *too much* constraint (mild over-suppression the user can override), not too little (silent over-building).

## Mechanism

### Structure
```
on every response:
    am I still in ponytail mode?
      explicit "stop ponytail"/"normal mode" seen? → off
      otherwise                                    → ON  (even if unsure)
config resolution:
    env? config? → use it
    neither      → DEFAULT_MODE = full
```
The asymmetry is the point: a clear off-signal is required to disable; absence of any signal means on.

### Enforcement
- Prose self-monitoring rule in the persistence clause (re-injected every session/turn).
- Code-level default in `ponytail-config.js:getDefaultMode()` falling through to `full`.
- Per-turn re-injection (OpenCode/pi) physically re-asserts the constraint every turn, structurally reinforcing the "active every response" claim.

### Variations
- The user-facing default mode can be set to `off` via env/config (`ponytail-config.js`), which inverts the default *at the system boundary* — but within an active session, the in-conversation rule still defaults to on under ambiguity.
- pi-extension and OpenCode detect "stop ponytail"/"normal mode" in user input to flip off (`pi-extension/index.js:132-139`), making the off-signal the only thing that overrides the sticky default.

## Cross-References

### Relies On Assumptions
- An always-on persona drifts off over a session unless biased to persist.
- Mild over-suppression (constraint stays on when it maybe shouldn't) is a cheaper error than silent reversion to over-building.
- The host model honors a self-monitoring instruction across a long context.

### Protected By Interceptions
- This pattern *is* the anti-drift interception named in the framework report (persistence clause intercepts mode drift).
- "When NOT to be lazy" (SKILL.md:76-92) ensures the sticky constraint never overrides safety/explicit-request, so defaulting-on cannot cause harm.

### Composes With Patterns
- `ponytail--behavioral--re-anchor-persona-every-response` (the behavioral expression of persistence)
- `ponytail--organizational--mode-flag-file-state-machine` (the persisted-state counterpart of the in-conversation default)
- `ponytail--organizational--layered-fallback-ruleset-redundancy` (same fail-toward-constraint philosophy at the infrastructure layer)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--behavioral--escalate-on-doubt-default.md` — a fail-closed-under-doubt rule, but it defaults toward *escalation/halt* rather than ponytail's default toward *continued action under constraint*. Useful contrast: same "doubt has a default" structure, opposite resolution.
- **superpowers** `superpowers--cognitive--uncertainty-escalation.md` — uncertainty triggers escalation; ponytail uniquely resolves uncertainty *inward* (stay constrained, default the answer) rather than *outward* (ask).

### Theory Linkage
Serves a **drift/decay error-theory**: the framework's main failure mode is its own constraint wearing off, and the remedy is an asymmetric default that makes ambiguity safe. It also serves the **economy-of-output theory** by ensuring the suppression stays applied across the whole session, not just its start.

## Economic Attributes
- **Cost Tier**: low — a default-resolution rule, no extra work.
- **When to Skip**: only on an explicit user off-signal.
- **Tradeoff**: gains durable constraint persistence at the risk of occasional over-suppression when the user *wanted* the fuller version but did not say "stop ponytail" (mitigated by the lite level and explicit-request carve-out).
