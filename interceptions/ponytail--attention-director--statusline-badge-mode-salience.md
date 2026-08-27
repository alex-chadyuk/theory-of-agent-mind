# Interception: Statusline Badge Keeps Active Mode Salient

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: Invisible mode state — the user (and indirectly the agent) loses track of whether ponytail is active and at what intensity, leading to confusion about why output is minimized or surprise that the constraint is/isn't on
- **Delivery Mechanism**: hook (statusline command reading the flag file)

## Source Evidence

- **File**: hooks/ponytail-statusline.sh
- **Lines**: 1-11
- **Quote**:
> flag="$HOME/.claude/.ponytail-active"
> [ -f "$flag" ] || exit 0
> mode=$(head -n1 "$flag" | tr -d '[:space:]')
> if [ -z "$mode" ] || [ "$mode" = "full" ]; then
>     printf '\033[38;5;108m[PONYTAIL]\033[0m'
> else
>     printf '\033[38;5;108m[PONYTAIL:%s]\033[0m' "$(printf '%s' "$mode" | tr '[:lower:]' '[:upper:]')"
> fi

## The Interception

### Trigger
Rendered continuously in the Claude Code statusline whenever the flag file exists. The SessionStart hook proactively offers to wire it up if unconfigured (activate.js:52-67).

### Redirect
Surface the active mode as a persistent visual badge: `[PONYTAIL]` (full/default) or `[PONYTAIL:ULTRA]` / `[PONYTAIL:LITE]`. The redirect is of the *user's* attention — keeping the constraint's presence and intensity continuously visible rather than implicit.

### Mechanism
Structural — a statusline command (bash + PowerShell variants) reads the flag file and prints a colored badge. Absent flag → exit silently (no badge). This is a *display* attention-director aimed at the human operator, distinct from the prompt/hook directors aimed at the model. The activation hook's proactive setup nudge (activate.js:61-66, "Proactively offer to set this up for the user on first interaction") is itself a small attention-director ensuring the badge gets configured.

## Failure Mode Analysis

### What Goes Wrong Without This
The user can't tell ponytail is on, or at what level. They are surprised when the agent ships a one-liner ("why is it being so terse?"), or they think they switched to ultra but didn't. The mode state lives in a flag file the user never sees. The badge makes the otherwise-invisible constraint legible, reducing the "why is the agent behaving this way" confusion.

### How Common Is This Failure
Mode-state invisibility affects every session where the user isn't sure of the active intensity. The framework treats it as worth a cross-platform (bash + ps1) statusline implementation and a proactive setup nudge.

### Model Specificity
Model-independent — it is a UI affordance for the human, not an LLM behavior.

## Layering

### Layer Depth
First-order, but secondary support — it reinforces the persistence clause and the mode-resolution/override interceptions by making their result visible. It guards against *user* confusion rather than agent failure, so it is a human-facing layer atop the model-facing constraint stack.

### Related Interceptions
- `ponytail--priority-override--explicit-ponytail-command-overrides-default` (the badge reflects the result of a mode change)
- `ponytail--priority-override--mode-resolution-env-config-default` (the badge surfaces the resolved mode)
- `ponytail--behavioral-guardrail--active-every-response-no-drift` (the badge is the visible proof the constraint is on)

### Guards Pattern
Guards the flag-file mode-state-machine pattern by rendering its state to the user.

### Based On Assumption
A persistent behavioral constraint must be visible to the operator or it produces confusion; users need a continuous indicator of whether/how strongly the agent is constrained. Mode state hidden in a flag file is effectively invisible.

## Effectiveness

### Evidence of Effectiveness
Cross-platform implementation (sh + ps1, the latter guarded by tests/hooks-windows.test.js per ponytail.md:126) and a proactive activation-hook nudge show the author invested in making the badge reliably present. It is a small, robust, deterministic UI piece.

### Potential Weaknesses
Purely informational — it does not enforce anything, only displays. Requires statusline configuration (the hook only *offers* to set it up). Tier-D thin-copy hosts have no statusline, so mode is invisible there. Reads only the first line of the flag file; a malformed flag could mis-render.

### Comparable Approaches
Analogous to AI-SDLC's version-staleness banner / sentinel surfacing — both make hidden framework state visible to the operator. Ponytail's is a minimal, always-present mode indicator rather than a conditional warning.
