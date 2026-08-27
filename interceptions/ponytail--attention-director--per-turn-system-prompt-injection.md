# Interception: Per-Turn System-Prompt Injection (OpenCode / pi)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: Mid-session constraint decay — on hosts without a persistent SessionStart context mechanism, a once-injected ruleset scrolls out of the model's effective attention as the conversation grows, and the agent drifts back to over-building
- **Delivery Mechanism**: hook (per-turn system-prompt transform / before_agent_start)

## Source Evidence

- **File**: .opencode/plugins/ponytail.mjs (and pi-extension/index.js:147)
- **Lines**: ponytail.mjs:47 (`experimental.chat.system.transform`); index.js:147 (`before_agent_start`)
- **Quote** (per framework report ponytail.md:121-122):
> Appends `getPonytailInstructions(mode)` to the system prompt each turn [...]
> Per-turn system-prompt injection (pi) [...] Appends the instructions to the
> system prompt unless mode is off

## The Interception

### Trigger
Every chat turn (OpenCode `experimental.chat.system.transform`) / every agent start (pi `before_agent_start`). Re-fires on each turn, not just at session start.

### Redirect
Re-append the mode-filtered ruleset (`getPonytailInstructions(mode)`) to the system prompt at the start of every turn, so the constraint is freshly present in the model's most-attended context each time it acts. The redirect keeps the constraint at the top of the prompt rather than buried in conversation history.

### Mechanism
Structural per-turn hook using the shared instruction builder (the same `getPonytailInstructions` used by SessionStart). OpenCode persists `/ponytail` mode switches via `command.execute.before` to a flag file beside the opencode config; pi resolves mode from session entries and listens for "stop ponytail" on input. The README notes the apparent cost is mitigated because the injected text is prompt-cached (benchmarks/README.md:79).

## Failure Mode Analysis

### What Goes Wrong Without This
On a per-turn-injection host, a single session-start injection would scroll away by turn 20 and the agent reverts to defaults. Per-turn injection guarantees the constraint is in-context every time the agent generates — the mechanical realization of "ACTIVE EVERY RESPONSE" for hosts whose architecture doesn't keep SessionStart context pinned.

### How Common Is This Failure
Attention decay over long sessions is universal. The framework treats it as severe enough to pay the per-turn injection cost (mitigated by prompt caching) on the Tier-B hosts that lack a persistent SessionStart slot.

### Model Specificity
Injection is model-independent; honoring it is Claude-class.

## Layering

### Layer Depth
First-order attention-director and the strongest mechanical enforcer of the persistence clause — it makes "active every response" literally true by re-injecting every response. It shares the fallback-ruleset guard (degraded mode) with the SessionStart path.

### Related Interceptions
- `ponytail--behavioral-guardrail--active-every-response-no-drift` (the clause this most directly enforces)
- `ponytail--attention-director--sessionstart-ruleset-injection` (the Tier-A once-per-session counterpart)
- `ponytail--failure-mode-countermeasure--fallback-ruleset-degraded-mode` (shared degraded-mode guard)
- `ponytail--attention-director--mode-filter-context-budget` (filtering applied to the injected body)

### Guards Pattern
Guards the context-injection pattern against per-turn attention decay.

### Based On Assumption
Even an explicitly persistent prompt clause decays as conversation length grows; the only reliable enforcement is physical re-presentation each turn. Prompt caching makes per-turn re-injection cheap enough to be worth it.

## Effectiveness

### Evidence of Effectiveness
The README's prompt-cache note (benchmarks/README.md:79) addresses the obvious cost objection, indicating the author measured/considered the trade. The shared builder means per-turn and session-start injection are tested by the same code paths (hooks/adapter tests, ponytail.md:186). The OpenCode "applies next turn, not current" caveat (ponytail.md:151) shows the timing was reasoned.

### Potential Weaknesses
"Applies next turn, not current" (OpenCode) means a mode change lags one turn. Per-turn injection still competes for attention with a growing conversation, just from a better position. Prompt-caching savings depend on the host actually caching the injected block; a host that doesn't pays full cost each turn.

### Comparable Approaches
Per-turn system-prompt injection is a strong form of the AI-SDLC SubagentStart re-injection idea. Ponytail's use of one shared builder for both session-start and per-turn paths is an efficient single-source design.
