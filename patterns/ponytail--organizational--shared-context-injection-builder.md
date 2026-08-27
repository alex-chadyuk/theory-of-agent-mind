# Pattern: Shared Context-Injection Builder (Mode-Filtered)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: context-injection (one builder, many delivery points)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-instructions.js
- **Lines**: 71-86
- **Quote**:
> function getPonytailInstructions(mode) {
>   const configuredMode = normalizePersistedMode(mode) || DEFAULT_MODE;
>   if (INDEPENDENT_MODES.has(configuredMode)) {
>     return 'PONYTAIL MODE ACTIVE — level: ' + configuredMode + '. Behavior defined by /ponytail-' + configuredMode + ' skill.';
>   }
>   const effectiveMode = normalizeMode(configuredMode) || DEFAULT_MODE;
>   try {
>     return 'PONYTAIL MODE ACTIVE — level: ' + effectiveMode + '\n\n' +
>       filterSkillBodyForMode(fs.readFileSync(SKILL_PATH, 'utf8'), effectiveMode);
>   } catch (e) {
>     return getFallbackInstructions(effectiveMode);
>   }
> }

### Additional Occurrences
- **hooks/ponytail-activate.js:40** — Claude/Codex/Copilot SessionStart calls `getPonytailInstructions(mode)`.
- **.opencode/plugins/ponytail.mjs:17,50** — OpenCode imports and calls the same builder in its per-turn `system.transform`.
- **pi-extension/index.js:12,149** — pi imports and calls the same builder in `before_agent_start`.
- **hooks/ponytail-instructions.js:11-37** — `filterSkillBodyForMode` strips intensity-table rows and worked examples that belong to *other* modes, keeping normal rule bullets verbatim (the context-budget optimization).

## Pattern Description

A single function, `getPonytailInstructions(mode)`, builds the ruleset text, and **every injection point on every host calls it** — SessionStart hooks (Claude/Codex/Copilot), the OpenCode per-turn `system.transform`, and the pi `before_agent_start` listener. The CommonJS module is even bridged into the OpenCode ES module via `createRequire` so the one builder serves both module systems. There is exactly one place where the injected ruleset is assembled, regardless of host or injection timing (session-start vs per-turn).

The builder does three things in one place: (1) resolves the mode (including the `review` "independent mode" short-circuit that returns a pointer to the review skill instead of the ladder); (2) reads the runtime source (SKILL.md) and applies `filterSkillBodyForMode` to strip rows/examples belonging to inactive intensity levels — so a `lite` session is never injected with `ultra`'s example, a context-budget optimization; (3) falls back to a hardcoded ruleset if SKILL.md can't be read. All hosts inherit all three behaviors for free by calling the shared builder.

## Underlying Theory

The belief is the same single-source logic applied to *runtime injection* rather than to *static copies*: if each host built its own injection text, the hosts would inject divergent rulesets, mode-filtering would be implemented inconsistently, and the fallback would be missing on some hosts. Centralizing the builder guarantees every host injects identical, identically-filtered, identically-degraded text.

The mode-filtering is a deliberate context-budget theory: injecting the *whole* skill (all three intensity rows + all three worked examples) every session/turn wastes context on rules that don't apply to the active level. Filtering to the active mode keeps the injected payload minimal — itself a ponytail-style minimization applied to the framework's own context footprint (the framework dogfoods its laziness on its own injection cost). The builder amplifies cross-host consistency and per-injection economy simultaneously, from one code path.

## Mechanism

### Structure
```
getPonytailInstructions(mode):
    mode = normalize(mode) or DEFAULT_MODE
    if mode is an INDEPENDENT_MODE (review):
        return pointer to the corresponding skill
    try:
        body = read(SKILL.md)
        return header + filterSkillBodyForMode(body, mode)   # strip other modes' rows/examples
    catch:
        return getFallbackInstructions(mode)                 # hardcoded degraded ruleset

CALLERS (all delegate):
    Claude/Codex/Copilot SessionStart → getPonytailInstructions
    OpenCode system.transform (per turn) → getPonytailInstructions
    pi before_agent_start (per turn)     → getPonytailInstructions
```

### Enforcement
- Structural: there is one function; hosts cannot diverge because they all import it. OpenCode bridges CommonJS→ESM via `createRequire` rather than re-implementing.
- Tested: `tests/*.test.js` cover the OpenCode/Copilot/Gemini adapters and the filter (`filterSkillBodyForMode` is exported and unit-testable).
- The filter logic is robust to misclassification: a bullet whose label is *not* a mode name (e.g. "No unrequested abstractions:") is kept verbatim — the filter only strips lines keyed by a known mode (lite/full/ultra).

### Variations
- **Session-start delivery** (Tier A): builder called once per session/lifecycle-event.
- **Per-turn delivery** (Tier B): builder called every turn (OpenCode/pi).
- **Independent-mode short-circuit**: `review` mode returns a skill-pointer string instead of the filtered ladder.
- **Per-host output shaping**: `ponytail-runtime.js:writeHookOutput` wraps the builder's text differently per host (Copilot `additionalContext`, Codex `systemMessage`+`additionalContext`) — shaping is host-specific, but the *content* comes from the one builder.

## Cross-References

### Relies On Assumptions
- Per-host injection logic would diverge if not centralized.
- Injecting only the active mode's specifics is worth the filtering complexity (context budget matters).
- The host model honors injected system-prompt context.

### Protected By Interceptions
- `getFallbackInstructions` (the layered-fallback pattern) guards against the builder failing to read SKILL.md.

### Composes With Patterns
- `ponytail--organizational--single-source-of-truth-thin-adapters` (this is the runtime arm of the same SOT philosophy)
- `ponytail--organizational--layered-fallback-ruleset-redundancy` (the builder's catch branch)
- `ponytail--organizational--mode-flag-file-state-machine` (the `mode` argument the builder consumes comes from the flag file)
- `ponytail--behavioral--re-anchor-persona-every-response` (per-turn callers use this builder to re-anchor)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--organizational--session-and-subagent-context-injection.md` — shared injection across session and subagent; ponytail's is shared across *hosts and injection-timings*.
- **bmad** `bmad--organizational--config-driven-context-injection.md`, **prd-taskmaster** `prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md`, **claude-code** `claude-code--organizational--session-context-injection.md` — all session-context-injection variants; ponytail's distinguishing trait is one builder feeding *both* session-start and per-turn across five hosts, with mode-filtering.
- **open-spec** `open-spec--economic--per-request-context-injection.md`.

### Theory Linkage
Serves the **portability/consistency theory** at runtime (one builder → identical injection everywhere) and the **economy-of-output theory** reflexively (mode-filtering minimizes the framework's own injected context).

## Economic Attributes
- **Cost Tier**: low — one function call per injection; the filter trims the payload.
- **When to Skip**: `off` mode returns/injects nothing; `review` mode returns a short pointer instead of the full ruleset.
- **Tradeoff**: gains cross-host consistency and per-injection economy at the cost of a small shared-module dependency that every adapter must wire in (and the CommonJS↔ESM bridge for OpenCode).
