# Interception: "ACTIVE EVERY RESPONSE. No Drift Back to Over-Building."

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Persona/constraint drift — across a multi-turn session the agent gradually reverts to its default over-building behavior, the injected persona fading as the conversation lengthens and the original instruction scrolls out of attention
- **Delivery Mechanism**: prompt-text (reinforced by hook re-injection)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 22-26
- **Quote**:
> ## Persistence
>
> ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if
> unsure. Off only: "stop ponytail" / "normal mode". Default: **full**.

## The Interception

### Trigger
Always-on. Fires on every response, especially as the session lengthens and the model's attention to the original constraint decays. "Still active if unsure" specifically triggers on ambiguity about whether the mode still applies.

### Redirect
Keep the constraint engaged this turn and every turn. Under ambiguity, bias *toward* the constraint being on ("Still active if unsure"), not off. Deactivation requires an explicit user signal ("stop ponytail" / "normal mode") — the constraint never self-deactivates.

### Mechanism
Two-layer. (1) Prompt text: a dedicated `## Persistence` header (structurally salient) with absolute language ("EVERY RESPONSE", "No drift"). (2) Mechanical re-injection: the SessionStart hook (ponytail-activate.js) and per-turn injectors (OpenCode `experimental.chat.system.transform`, pi `before_agent_start`) physically re-append the ruleset so the text never scrolls out of context. The prompt asserts persistence; the hooks enforce it.

## Failure Mode Analysis

### What Goes Wrong Without This
By turn 15 the agent has "forgotten" it is in lazy mode and writes a 50-line factory for the next request — the exact over-build the persona exists to suppress. Single-injection personas decay; the AI-SDLC KB documents the same risk ("Context can be diluted in long sessions… later messages may drown it"). Ponytail's whole value evaporates if the constraint is per-turn-forgettable.

### How Common Is This Failure
Universal for single-injection persona instructions in long sessions. The framework treats it as certain enough to warrant both a dedicated prompt section *and* mechanical per-turn re-injection — belt and suspenders.

### Model Specificity
Claude-class. Strong instruction-followers honor "EVERY RESPONSE"; the per-turn hook re-injection is the model-agnostic backstop for weaker followers.

## Layering

### Layer Depth
First-order behavioral guardrail, but its enforcement is itself layered: the prompt clause is guarded by the hook/injection mechanism. The "Still active if unsure" sub-clause is a small meta-interception — it catches the *evasion route* of "I wasn't sure the mode still applied, so I dropped it."

### Related Interceptions
- `ponytail--attention-director--sessionstart-ruleset-injection` (the mechanical enforcer of persistence at session start)
- `ponytail--attention-director--per-turn-system-prompt-injection` (per-turn re-enforcement)
- `ponytail--failure-mode-countermeasure--fallback-ruleset-degraded-mode` (guards the injection that guards persistence)
- `ponytail--attention-director--statusline-badge-mode-salience` (keeps mode visible to the user)

### Guards Pattern
Guards the persona/constraint-injection pattern against attention decay over a session.

### Based On Assumption
LLM adherence to an injected persona decays over conversation length; the model will silently drift to defaults unless the constraint is both asserted as always-on and physically re-presented each turn.

## Effectiveness

### Evidence of Effectiveness
The dual mechanism (prompt + hook) is itself the evidence the author considers prompt-text insufficient. The benchmark rig spawns "one fresh subagent per task" (ponytail.md:105), which sidesteps drift entirely — meaning the benchmarks do *not* directly test multi-turn persistence; this guardrail's effectiveness in long sessions is asserted/architected, not measured.

### Potential Weaknesses
A long session can still dilute the re-injected text among thousands of tokens of code; "Still active if unsure" relies on the model correctly recognizing its own uncertainty. The Tier-D thin-copy hosts (Cursor/Windsurf/etc.) have *no* per-turn hook — they rely on always-on rule files, so persistence there is host-dependent and weaker.

### Comparable Approaches
AI-SDLC re-injects governance via SessionStart and SubagentStart hooks for the same anti-drift reason. Ponytail adds an explicit prompt-level "Still active if unsure" tie-breaker that AI-SDLC lacks.
