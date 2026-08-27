# Pattern: Re-Anchor the Persona Every Response (Anti-Drift)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene (persistence / anti-drift)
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
- **hooks/ponytail-instructions.js:42-43** — the fallback ruleset leads with "## Persistence ... ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure." — persistence is considered minimum-viable ruleset content.
- **.opencode/plugins/ponytail.mjs:47-51** — `experimental.chat.system.transform` pushes the ruleset onto the system prompt *every turn*, structurally re-anchoring the persona.
- **pi-extension/index.js:147-150** — `before_agent_start` re-appends `getPonytailInstructions(currentMode)` to the system prompt on every agent start.
- **hooks/hooks.json:5** (per framework report:119) — SessionStart hook re-injects on start/resume/clear/compact, re-anchoring after each context reset.

## Pattern Description

The persona must be **re-asserted on every single response** — "ACTIVE EVERY RESPONSE. No drift back to over-building." This is a behavioral commitment (the agent re-adopts the lazy-senior-dev stance each turn) backed by an infrastructural one (the host re-injects the ruleset each turn or each session-event). The pattern exists because a persona injected once decays: as a conversation grows, the agent's adherence to early-context instructions weakens, and its default over-building gradient reasserts itself.

There are two reinforcing layers. (1) The *instructional* layer: the persistence clause tells the model to treat itself as in-mode every response and to resist drift. (2) The *structural* layer: per-turn injection (OpenCode/pi) physically re-places the ruleset into the system prompt every turn, and SessionStart re-injection (Claude/Codex/Copilot) re-anchors after every context-clearing event (resume, clear, compact). The structural layer makes the instructional claim ("active every response") literally true on the hosts that support it.

## Underlying Theory

The belief is that an always-on behavioral mode **drifts off** without continuous reinforcement. Single-shot injection is insufficient: the further the conversation moves from the injection point, the weaker the constraint, until the agent silently reverts to over-building. The framework treats this drift as its primary self-failure mode (it appears in the persistence clause, the sticky default, and the per-turn injection machinery).

Re-anchoring counters decay by making the constraint *fresh* at the point of every response. The structural per-turn injection is the strongest form — it pays a (cache-discounted) token cost each turn to guarantee the ruleset is present rather than relying on the model's memory of a distant injection. The benchmark note that injected text is prompt-cached (framework report:177) is what makes the per-turn re-anchor economically viable: the framework can afford to re-assert the persona constantly because the repeated text is cheap. This amplifies persona durability across long sessions, which the framework values precisely because its whole intervention is behavioral and therefore fragile.

## Mechanism

### Structure
```
INSTRUCTIONAL (the model's commitment):
    every response: re-adopt lazy-senior-dev stance; resist over-building drift

STRUCTURAL (the host's reinforcement):
    Tier A (Claude/Codex/Copilot): SessionStart hook re-injects on start/resume/clear/compact
    Tier B (OpenCode/pi): per-turn transform re-appends ruleset to system prompt every turn
    Tier C/D (Gemini/Cursor/etc): always-on context file held as standing rules
```

### Enforcement
- Instructional: the persistence clause, preserved even in the fallback ruleset (a sign the author considers it load-bearing).
- Structural: hooks (`ponytail-activate.js`), the OpenCode `system.transform`, and the pi `before_agent_start` listener actively re-inject — this is the strongest enforcement in the framework (most other rules are prose-only).
- The intensity filter (`filterSkillBodyForMode`, ponytail-instructions.js:11-37) trims the re-injected text to the active level so re-anchoring stays context-budget-cheap.

### Variations
- **Tier A** (full plugin): event-driven re-injection (session lifecycle events).
- **Tier B** (per-turn): turn-driven re-injection — the strongest re-anchor.
- **Tier C/D** (instruction-only): the host holds the rule file as always-on context; re-anchoring is delegated to the host's own context mechanism (weakest, no explicit re-injection).

## Cross-References

### Relies On Assumptions
- An always-on persona decays over a long conversation unless continuously re-asserted.
- Re-injected text is cheap enough (prompt-cached) to repeat every turn.
- The host model honors a freshly-re-anchored constraint each response.

### Protected By Interceptions
- This pattern *is* the anti-drift interception (framework report:214); it operationalizes the "Still active if unsure" sticky default.

### Composes With Patterns
- `ponytail--cognitive--default-to-constraint-under-uncertainty` (the cognitive rule re-anchoring enforces)
- `ponytail--organizational--shared-context-injection-builder` (the machinery that performs the structural re-anchor)
- `ponytail--organizational--mode-flag-file-state-machine` (per-turn injection reads the current mode from the flag)

### Instances Across Frameworks
- **claude-code** `claude-code--organizational--session-context-injection.md` — session-start injection of standing rules; ponytail extends it to *per-turn* on some hosts.
- **open-spec** `open-spec--economic--per-request-context-injection.md` — per-request re-injection, a near-identical structural pattern, also justified by caching.
- **prd-taskmaster** `prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md`.

### Theory Linkage
Serves a **drift/decay error-theory**: the framework's main failure is its own constraint wearing off, and continuous re-anchoring is the structural remedy. It is the behavioral+infrastructural complement to the cognitive sticky-default pattern.

## Economic Attributes
- **Cost Tier**: low-to-medium — per-turn injection costs tokens each turn, mitigated by prompt caching and intensity-filtering of the injected text.
- **When to Skip**: in `off` mode no injection occurs; Tier C/D delegate re-anchoring to the host and pay no explicit per-turn cost.
- **Tradeoff**: gains durable persona persistence across long sessions at a (cached, filtered) per-turn token cost.
