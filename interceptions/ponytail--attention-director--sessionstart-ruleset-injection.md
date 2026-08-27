# Interception: SessionStart Hook Injects the Mode-Filtered Ruleset

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: Context-loss at session boundary — a new/resumed/cleared/compacted session starts with no ponytail constraint loaded, so the agent runs at its default over-building behavior until (if ever) the rules are read
- **Delivery Mechanism**: hook (SessionStart returning injected context)

## Source Evidence

- **File**: hooks/ponytail-activate.js
- **Lines**: 23-72
- **Quote**:
> const mode = getDefaultMode();
> [...]
> // 2. Emit the ponytail ruleset, filtered to the active intensity level.
> let output = getPonytailInstructions(mode);
> [...]
> writeHookOutput('SessionStart', mode, output);

## The Interception

### Trigger
Session start / resume / clear / compact (hooks.json:5). Fires automatically, before any user prompt, on every session boundary.

### Redirect
Before the agent does anything, inject the full ponytail ruleset — filtered to the active intensity by `filterSkillBodyForMode` — as hidden SessionStart context, and write the flag file at the resolved mode. The agent begins the session already constrained, rather than acquiring the constraint reactively.

### Mechanism
Structural hook. `getPonytailInstructions(mode)` reads SKILL.md, strips frontmatter, and filters out intensity-table rows and worked examples that belong to *other* modes (ponytail-instructions.js:11-37), keeping normal rule bullets verbatim — a context-budget optimization so only the active level's specifics load. If SKILL.md is unreadable, it falls back to the hardcoded ruleset (ponytail-instructions.js:39-69). "off" mode skips injection entirely (activate.js:25-30). On Claude, it also appends a statusline-setup nudge if unconfigured (activate.js:43-67).

## Failure Mode Analysis

### What Goes Wrong Without This
The user opens a session and asks for a feature; the agent, with no constraint loaded, builds the full over-engineered version. The constraint only takes effect if/when the SKILL.md is explicitly read — and the benchmark notes that explicit read costs a ~3k-token "skill-read tax" the hook avoids ("production sessions get rules injected by the SessionStart hook and don't pay it", results/2026-06-12-caveman-vs-ponytail.md:69-71). Without injection, the framework is latent, not active.

### How Common Is This Failure
Every session boundary. The framework treats SessionStart injection as the primary activation path for the Tier-A hosts (Claude/Codex/Copilot).

### Model Specificity
The injection is model-independent (a hook). The *honoring* of the injected ruleset is Claude-class — the llama3.2 result shows injection alone doesn't produce the behavior on a weak model (results/2026-06-15-llama3.2-local.md).

## Layering

### Layer Depth
First-order attention-director, but it is the *enforcement substrate* for the persistence clause (`active-every-response-no-drift`) — the prompt asserts always-on, the hook physically loads it. It is guarded by the fallback ruleset (degraded-mode countermeasure). Two layers below it: mode resolution (which mode) and mode filtering (which rules).

### Related Interceptions
- `ponytail--behavioral-guardrail--active-every-response-no-drift` (the persistence clause this enforces at the boundary)
- `ponytail--attention-director--per-turn-system-prompt-injection` (the Tier-B per-turn counterpart)
- `ponytail--failure-mode-countermeasure--fallback-ruleset-degraded-mode` (guards this injection when SKILL.md is unreadable)
- `ponytail--priority-override--mode-resolution-env-config-default` (supplies the mode)
- `ponytail--attention-director--mode-filter-context-budget` (the filtering applied here)

### Guards Pattern
Guards the context-injection organizational pattern at the session boundary; ensures the agent starts constrained.

### Based On Assumption
Session boundaries are stateless; the constraint must be re-injected mechanically, not relied upon to persist in the model's memory. Injection is cheaper and more reliable than waiting for the agent to read a skill file.

## Effectiveness

### Evidence of Effectiveness
The benchmark explicitly credits the SessionStart hook with eliminating the per-call skill-read tax that the eval rig pays (results/2026-06-12-caveman-vs-ponytail.md:69-71) — direct evidence the injection is the production activation path. Unit-tested (hooks tests). Fail-safe: flag write and statusline detection both silent-fail without blocking the session (activate.js:35-37, :68-70).

### Potential Weaknesses
Injected context can be diluted over a long session (same weakness AI-SDLC's session-start injection has) — which is *why* the Tier-B hosts add per-turn re-injection. Tier-A relies on a single injection plus the persistence prompt clause. If `getDefaultMode` resolves wrong, the wrong intensity injects silently.

### Comparable Approaches
Directly parallels AI-SDLC's `session-start.js` governance injection (the KB calibration example). Ponytail's distinction is the *mode-filtering* of the injected body for context budget and the embedded fallback — AI-SDLC injects a fixed governance block; ponytail injects an intensity-tailored slice.
