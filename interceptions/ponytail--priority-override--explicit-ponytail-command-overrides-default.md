# Interception: Explicit `/ponytail <level>` Overrides the Resolved Default and Persists

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: priority-override
- **Target Failure Mode**: In-session intent ignored — the user changes intensity mid-session ("/ponytail ultra", "stop ponytail") but the agent keeps running at the resolved default, or the change doesn't persist across turns, so the user's explicit control is silently lost
- **Delivery Mechanism**: hook (UserPromptSubmit parser + flag-file state)

## Source Evidence

- **File**: hooks/ponytail-mode-tracker.js
- **Lines**: 17-51
- **Quote**:
> if (/^[/@$]ponytail/.test(prompt)) {
>   [...]
>   if (mode && mode !== 'off') {
>     setMode(mode);
>     writeHookOutput('UserPromptSubmit', mode, 'PONYTAIL MODE CHANGED — level: ' + mode);
>   } else if (mode === 'off') { clearMode(); [...] }
> }
> if (/\b(stop ponytail|normal mode)\b/i.test(prompt)) { clearMode(); [...] }

## The Interception

### Trigger
A user prompt containing `/ponytail[-review] [level]` (or `@`/`$` host-variant prefixes), or "stop ponytail" / "normal mode". Parsed on every UserPromptSubmit.

### Redirect
The explicit command overrides whatever the resolved default was, writes the new mode to the flag file (so it persists for subsequent turns), and emits a "PONYTAIL MODE CHANGED" context line. "stop ponytail"/"normal mode" clears the flag entirely. The level "persists until changed or session end" (SKILL.md:98).

### Mechanism
Structural — a UserPromptSubmit hook parses the prompt, maps the command to a valid mode, and mutates persisted flag-file state via `setMode`/`clearMode` (ponytail-runtime.js). The persistence (flag file) is what makes the override survive across turns rather than applying once. The deactivation regex (`stop ponytail|normal mode`) is a second, prose-level escape hatch parallel to the slash command.

## Failure Mode Analysis

### What Goes Wrong Without This
The user types "/ponytail ultra" expecting more aggressive minimization, but the agent ignores it (or applies it for one turn then reverts to the env/config default). The user's real-time control over the constraint is non-functional. Conversely, a user who types "stop ponytail" to disable it keeps getting minimized output — the most frustrating failure, because the user explicitly asked to stop.

### How Common Is This Failure
Any session where the user adjusts intensity. The framework treats real-time control as essential enough to ship a dedicated UserPromptSubmit hook (Tier A/B) and document persistence semantics in the SKILL.md Boundaries.

### Model Specificity
Model-independent for the parsing/persistence (structural). The *application* of the new mode is then model-dependent (the injected ruleset is honored by the LLM).

## Layering

### Layer Depth
First-order priority-override that sits *above* the env/config/default resolution (`mode-resolution-env-config-default`) — an explicit in-session command beats the resolved default. Two-tier precedence: session-explicit > resolved-default. Feeds the per-turn injection (the new mode changes what gets injected).

### Related Interceptions
- `ponytail--priority-override--mode-resolution-env-config-default` (the default this overrides)
- `ponytail--attention-director--statusline-badge-mode-salience` (surfaces the active mode after a change)
- `ponytail--attention-director--per-turn-system-prompt-injection` (re-injects at the new level)

### Guards Pattern
Guards the flag-file mode-state-machine pattern; ensures user intent mutates the persisted state, not just one turn.

### Based On Assumption
The user must be able to dial the constraint in real time and have it stick; a per-turn-only change would be useless. The user is trusted as the authority over intensity (consistent with "User insists → build it").

## Effectiveness

### Evidence of Effectiveness
Structural and unit-tested (hooks tests, ponytail.md:186). The OpenCode adapter even documents a known timing quirk ("Mode applies next turn, not current", ponytail.md:151) — evidence the persistence semantics were carefully reasoned. The `@`/`$` prefix normalization (mode-tracker:17-19) shows cross-host robustness.

### Potential Weaknesses
The OpenCode "next turn, not current" gap means a /ponytail switch doesn't affect the turn it was issued in — a surprise. Flag-file location is host-specific, so state doesn't share across hosts. The deactivation regex is substring-based (`\bstop ponytail\b`) and could in principle false-trigger on a user *discussing* stopping ponytail rather than commanding it.

### Comparable Approaches
Standard slash-command + persisted-state pattern. AI-SDLC uses mode/budget config rather than a real-time intensity dial; ponytail's single-axis live dial (lite/full/ultra/off) is simpler and more interactive.
