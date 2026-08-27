# Pattern: Per-Host Output Shaping (Content Shared, Envelope Adapted)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: context-injection (host-specific envelope over shared content)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-runtime.js
- **Lines**: 24-43
- **Quote**:
> function writeHookOutput(event, mode, context = '') {
>   if (isCopilot) {
>     // Copilot reads additionalContext on SessionStart; ignores output elsewhere.
>     process.stdout.write(JSON.stringify(
>       event === 'SessionStart' && context ? { additionalContext: context } : {}));
>     return;
>   }
>   if (isCodex) {
>     const output = { systemMessage: `PONYTAIL:${mode.toUpperCase()}` };
>     if (context) {
>       output.hookSpecificOutput = { hookEventName: event, additionalContext: context };
>     }
>     process.stdout.write(JSON.stringify(output));
>     return;
>   }
>   process.stdout.write(context);
> }

### Additional Occurrences
- **hooks/ponytail-runtime.js:6-11** — host detection by env-var sniffing: `COPILOT_PLUGIN_DATA` → Copilot, `PLUGIN_DATA` → Codex, else Claude.
- **.opencode/plugins/ponytail.mjs:50** — OpenCode shapes by pushing onto `output.system` (array) rather than stdout JSON.
- **pi-extension/index.js:149** — pi shapes by returning `{ systemPrompt: ... }` from `before_agent_start`.
- The *content* in all cases comes from the one shared builder (`getPonytailInstructions`); only the *envelope* differs.

## Pattern Description

The same ruleset content is wrapped in a **host-specific output envelope** chosen at runtime by sniffing host environment variables. Each host protocol expects the injected context in a different shape: Claude takes raw stdout; Codex expects `{ systemMessage, hookSpecificOutput: { additionalContext } }`; Copilot reads `{ additionalContext }` but *only* on SessionStart (and ignores output on other events); OpenCode wants the text pushed onto a `system` array; pi wants `{ systemPrompt }` returned. A single `writeHookOutput(event, mode, context)` function (plus the plugin-specific call sites for OpenCode/pi) encapsulates all this protocol-divergence in one place, so the *content* path stays unified while the *envelope* adapts.

This is the complement to the shared-injection-builder pattern. The builder guarantees the same *content* everywhere; this pattern guarantees that content is *delivered correctly* to each host's differing API. Together they implement "one behavior, many hosts" at both the content layer (builder) and the transport layer (shaping). The shaping also encodes host *quirks* as comments-in-code (e.g., "Copilot reads additionalContext on SessionStart; ignores output elsewhere"), capturing hard-won integration knowledge at the point it's used.

## Underlying Theory

The belief is that agent hosts have **incompatible injection protocols**, and a portable plugin must speak each one natively or its content silently fails to load. A correct ruleset wrapped in the wrong envelope is as useless as no ruleset — Copilot will ignore a non-`additionalContext` payload, Codex needs its `systemMessage` field, etc. So the framework isolates protocol-divergence into a single shaping function rather than scattering host-conditionals through every hook.

This is the separation-of-concerns principle applied to portability: *what to say* (the builder) is decoupled from *how to say it to this host* (the shaper). Centralizing the shaping means a new host is added by extending one function, and a protocol quirk is fixed in one place. The pattern amplifies portability robustness — the same content provably reaches every host because the transport adaptation is unified and testable (`tests/*.test.js` cover the Codex/Copilot/Gemini shaping, including a Windows-PowerShell regression). The env-var sniffing keeps the host detection automatic (no per-host config), consistent with the framework's "no config" stance.

## Mechanism

### Structure
```
content = getPonytailInstructions(mode)        # shared builder (one source)
detect host (env sniff): COPILOT_PLUGIN_DATA → copilot
                         PLUGIN_DATA          → codex
                         else                 → claude
shape envelope by host:
    claude  → raw stdout(content)
    codex   → JSON{ systemMessage: PONYTAIL:MODE, hookSpecificOutput:{ additionalContext: content } }
    copilot → JSON{ additionalContext: content } only on SessionStart, else {}
    opencode→ output.system.push(content)         # plugin call site
    pi      → return { systemPrompt: base + content }  # plugin call site
```

### Enforcement
- Centralized in `writeHookOutput` for the hook-based hosts; the two per-turn plugins (OpenCode/pi) shape at their single call site.
- Tested per host (`tests/hooks-windows.test.js` guards the PowerShell statusline path; adapter tests cover Codex/Copilot/Gemini).
- Host detection is automatic via env vars — no user configuration of host type.

### Variations
- **stdout-raw** (Claude): no envelope.
- **JSON-systemMessage+additionalContext** (Codex): full envelope with a mode badge.
- **JSON-additionalContext, SessionStart-only** (Copilot): envelope plus an event guard (Copilot ignores other events).
- **array-push** (OpenCode) / **return-object** (pi): plugin-API shaping rather than stdout.

## Cross-References

### Relies On Assumptions
- Agent hosts have mutually-incompatible injection protocols.
- Correct content in the wrong envelope silently fails to load (so transport correctness matters as much as content).
- Host type can be reliably detected from environment variables.

### Protected By Interceptions
- The Copilot event-guard (`SessionStart && context`) intercepts wasted output on events Copilot ignores.

### Composes With Patterns
- `ponytail--organizational--shared-context-injection-builder` (supplies the content this shapes — content/transport split)
- `ponytail--organizational--single-source-of-truth-thin-adapters` (this is the transport layer of the thin-adapter philosophy)
- `ponytail--organizational--mode-flag-file-state-machine` (the Codex `systemMessage` carries the mode badge)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--behavioral--json-envelope-contract.md` — a structured-envelope contract for agent I/O; ponytail's envelope is *host-protocol* shaping rather than a semantic contract.
- The breadth of host-protocol adaptation (5+ distinct injection shapes from one content path) is distinctive to ponytail's portability-first design.

### Theory Linkage
Serves the **portability/consistency theory** at the transport layer: "one behavior everywhere" requires not just shared content but correct delivery to each host's API. It is the necessary complement to the shared-builder pattern — content unity is worthless without transport correctness.

## Economic Attributes
- **Cost Tier**: low — a branch on detected host plus a string/JSON wrap per injection.
- **When to Skip**: instruction-only tiers (Cursor/Windsurf/Gemini) need no shaping — the host reads a static file directly.
- **Tradeoff**: gains correct native delivery to many heterogeneous hosts from one content path, at the cost of per-host envelope branching and the integration knowledge it encodes.
