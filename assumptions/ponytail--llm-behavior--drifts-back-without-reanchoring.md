# Assumption: The LLM Drifts Back to Over-Building Over a Session Unless Re-Anchored Every Response

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 22-26
- **Quote**:
> ## Persistence
> ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure. Off only: "stop ponytail" / "normal mode". Default: **full**.

### Supporting Evidence
- **File**: hooks/ponytail-instructions.js, Lines 42-43 — even the degraded fallback ruleset repeats the clause verbatim: "ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure."
- **File**: .opencode/plugins/ponytail.mjs, Lines 46-51 — the OpenCode plugin re-injects the ruleset *every turn* (`experimental.chat.system.transform`), the mechanical embodiment of re-anchoring.
- **File**: hooks/hooks.json, Lines 5 — SessionStart hook fires on "startup|resume|clear|compact" — re-anchors across session boundaries and after context compaction.

## The Assumption

The framework assumes that a constraint applied once will *decay* over a multi-turn session: the LLM gradually reverts to its over-building default unless the constraint is actively re-asserted on every response. "ACTIVE EVERY RESPONSE" and "No drift back to over-building" name this decay explicitly, and "Still active if unsure" assumes ambiguity is itself a drift vector (when uncertain, the model defaults *off*-constraint unless told otherwise). The per-turn injection mechanism exists to mechanically counteract this decay.

## Why This Is an Assumption

The opposite belief — that the model durably internalizes a constraint after one statement — would make persistence machinery unnecessary; the framework could inject the ruleset once and trust it to hold. Ponytail instead engineers re-anchoring at three levels (session start, every prompt, every turn) and writes the persistence clause into even the degraded fallback string, signaling the author treats constraint-decay as a first-class, reliable phenomenon. The "Still active if unsure" line additionally assumes the *direction* of drift is predictable: under ambiguity, the model relaxes the constraint rather than over-applying it, so the safe default is to keep it on.

## Implications

- Re-injection every turn (the prompt-caching assumption is what makes this affordable) is the central runtime mechanism.
- SessionStart re-fires on resume/clear/compact because context compaction is treated as a moment where the anchor is lost.
- "Still active if unsure" sets the failure-safe direction: ambiguity defaults toward the constraint, not away from it.
- The framework's persistence is a *behavioral* assumption made into *infrastructure* — most of the hook/plugin machinery exists to serve it.

## Dependencies and Conflicts

### Depends On
- Prompt-caching makes per-turn re-injection cheap (otherwise re-anchoring would be costly)
- The over-building default exists and is the thing being drifted-toward

### Conflicts With
- A "model durably internalizes instructions" assumption (would make re-anchoring redundant)
- Frameworks that set a system prompt once and trust persistence

### Related Patterns
- Context-injection pattern (session-start + per-turn variants)
- Mode-filtering keeps the re-injected anchor small

### Related Interceptions
- The persistence clause itself is the mode-drift interception
- Per-turn / session-start injection mechanically re-imposes the anchor

### Theory Linkage
- Serves the over-building theory: if over-building is the gravitational default, the constraint is not a state but a *force* that must be continuously applied, hence "every response."
