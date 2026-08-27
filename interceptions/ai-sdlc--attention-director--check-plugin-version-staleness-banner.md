# Interception: Check-Plugin-Version Staleness Banner (Non-Blocking)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Operator-runs-stale-plugin drift — operator installed the plugin weeks ago and has been pulling updates to the source repo but not the plugin; behaviour drifts silently from the current source contract
- **Delivery Mechanism**: SessionStart hook (`check-plugin-version.js`) that fetches marketplace.json, compares versions, prints yellow banner on stderr if stale, never blocks
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/hooks/check-plugin-version.js
- **Lines**: 230-243
- **Quote**:
> function maybeNag(installed, latest) {
>   if (!installed || !latest) return;
>   if (compareSemver(latest, installed) <= 0) return;
>   // Yellow ANSI; trailing reset. stderr only — never pollutes stdout, which
>   // is reserved for the hook protocol response.
>   const YELLOW = '\x1b[33m';
>   const RESET = '\x1b[0m';
>   process.stderr.write(
>     `${YELLOW}⚠ ai-sdlc plugin v${installed} installed, v${latest} available.\n` +
>       `  Run: /plugin update ai-sdlc && /reload-plugins\n` +
>       `  Changelog: https://github.com/ai-sdlc-framework/ai-sdlc/releases${RESET}\n`,
>   );
> }

## The Interception

### Trigger
SessionStart. The hook fetches the marketplace.json from `main` on GitHub raw, compares the installed plugin version against the published latest. Trigger fires when `latest > installed`.

### Redirect
One-time yellow banner on stderr instructing the operator to run `/plugin update ai-sdlc && /reload-plugins`. Never blocks the session. 24h cache (`~/.cache/ai-sdlc-plugin/version-check.json`) so the network call is once per day.

### Mechanism
- Hook reads `plugin.json` for installed version.
- Fetches `https://raw.githubusercontent.com/ai-sdlc-framework/ai-sdlc/main/.claude-plugin/marketplace.json`.
- 3-second timeout; silent on every failure mode (offline, 403, malformed JSON).
- Caches result for 24h.
- Honors `AI_SDLC_DISABLE_VERSION_CHECK=1` opt-out.
- Print mode (`/ai-sdlc version`) bypasses cache and emits structured status to stdout.

## Failure Mode Analysis

### What Goes Wrong Without This
Operator installs plugin, makes it part of muscle memory, never updates. Plugin v0.5.0 is still installed when v0.8.1 ships with new `blockedActions` patterns. Operator does work that the new plugin would have caught; the stale plugin doesn't catch it. Silent governance drift.

### How Common Is This Failure
Common in tool ecosystems with rapid iteration. The framework treats this as routine UX: nag, don't block. The same pattern as `pnpm`, `gh`, `kubectl`, `terraform`.

### Model Specificity
N/A — this is an operator-facing concern.

## Layering

### Layer Depth
First-order attention-director. Non-blocking by design: doesn't interfere with the SessionStart governance injection. Layered with:
- The `/ai-sdlc version` slash command (operator on-demand path)
- The 24h cache (cost control)
- The error logging when `AI_SDLC_PLUGIN_VERSION_CHECK_DEBUG=1`

### Related Interceptions
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — parallel SessionStart surface
- `ai-sdlc--failure-mode-countermeasure--ux-stay-out-of-the-way` — non-blocking design pattern

### Guards Pattern
Guards the plugin-currency operational hygiene pattern. Reinforces the framework's "we ship often, you should update often" cadence.

### Based On Assumption
Operators won't proactively check for updates; a single yellow line on session start is cheap enough to ignore but visible enough to act on. Blocking the session would be unacceptable UX.

## Effectiveness

### Evidence of Effectiveness
- Same UX pattern as established CLI tools (`pnpm`, `gh`, etc.) — operator pattern-match is high.
- 24h cache + 3-second timeout means cost is bounded.
- `/ai-sdlc version` slash command provides on-demand status when the operator wants it.
- Hermetic test at `check-plugin-version.test.mjs`.

### Potential Weaknesses
- Stderr-only — agents reading the output might miss it.
- Network failures are silent (no banner means either current or unable to check).
- The opt-out (`AI_SDLC_DISABLE_VERSION_CHECK=1`) is honored, so a determined operator can suppress permanently.

### Comparable Approaches
Standard CLI-tool nagger pattern. AI-SDLC's distinction is the integration with the SessionStart hook surface alongside governance injection.

## Theory Linkage

Supports **autonomy-theory** in the graduated-autonomy direction: nag rather than block. Supports **economic-theory** by bounding the network cost (24h cache, 3s timeout).
