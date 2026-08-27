# Pattern: Mode Flag-File State Machine

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation (persisted runtime state)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/ponytail-runtime.js
- **Lines**: 5-22
- **Quote**:
> const STATE_FILE = '.ponytail-active';
> const isCopilot = Boolean(process.env.COPILOT_PLUGIN_DATA);
> const isCodex = !isCopilot && Boolean(process.env.PLUGIN_DATA);
> let stateDir = getClaudeDir();
> if (isCodex) stateDir = process.env.PLUGIN_DATA;
> if (isCopilot) stateDir = process.env.COPILOT_PLUGIN_DATA;
> const statePath = path.join(stateDir, STATE_FILE);
> function setMode(mode) {
>   fs.mkdirSync(path.dirname(statePath), { recursive: true });
>   fs.writeFileSync(statePath, mode);
> }
> function clearMode() {
>   try { fs.unlinkSync(statePath); } catch (e) {}
> }

### Additional Occurrences
- **hooks/ponytail-activate.js:33-36** — SessionStart writes the resolved mode to the flag (`setMode(mode)`).
- **hooks/ponytail-mode-tracker.js** (per framework report:120) — UserPromptSubmit parses `/ponytail <level>` and updates the flag.
- **.opencode/plugins/ponytail.mjs:21-38** — OpenCode keeps its own `.ponytail-active` beside its config (`$XDG_CONFIG_HOME/opencode/`), read each turn.
- **hooks/ponytail-statusline.sh / .ps1** (per framework report:124) — the statusline reads the flag to print `[PONYTAIL]` / `[PONYTAIL:ULTRA]`.
- **Valid modes**: `ponytail-config.js:17` — `off/lite/full/ultra/review`.

## Pattern Description

The active intensity level is held as a tiny persisted **flag file** (`.ponytail-active`) whose contents are the current mode string. The file is the shared state between the components that *set* mode (SessionStart activation, UserPromptSubmit `/ponytail` parsing) and those that *read* it (the per-turn/per-session injection builder, the statusline badge). The location is host-specific — `~/.claude/` for Claude (overridable via `CLAUDE_CONFIG_DIR`), `$PLUGIN_DATA` for Codex, `$COPILOT_PLUGIN_DATA` for Copilot, `$XDG_CONFIG_HOME/opencode/` for OpenCode — resolved by sniffing host env vars.

The state machine has five states (`off/lite/full/ultra/review`) and well-defined transitions: SessionStart writes the *resolved default* (env > config > full); a `/ponytail <level>` command writes the new level; "stop ponytail"/"normal mode" clears/sets off; the level "persists until changed or session end." It is a deliberately minimal persistence mechanism — a single file holding a single word — rather than a database or structured config. (pi is the exception: it persists mode as a *session entry* via `appendEntry`/`resolveSessionMode` rather than a flag file, `pi-extension/index.js:17-30,64`.)

## Underlying Theory

The belief is that mode must **persist across the boundaries between components and turns** that don't share memory. The hook that parses a `/ponytail ultra` command (UserPromptSubmit) is a different process from the statusline script and from the injection that runs next turn; they have no shared in-memory state. A persisted flag is the minimal way to communicate "the user is in ultra now" across these process boundaries.

The host-specific location reflects a portability theory: each host has its own convention for where plugin data lives, and a portable plugin must write where the host expects (and where the host's statusline can read). The choice of a one-word flag file over anything richer is itself a ponytail-style minimization — the simplest persistence that works (the ladder applied to the framework's own state management; cf. README FAQ "Does it need a config? No."). The pattern amplifies cross-component coordination with the least possible machinery.

## Mechanism

### Structure
```
STATE: contents of .ponytail-active ∈ {off, lite, full, ultra, review}
LOCATION (host-sniffed):
    COPILOT_PLUGIN_DATA set → that dir
    PLUGIN_DATA set (Codex) → that dir
    else                    → getClaudeDir() (CLAUDE_CONFIG_DIR or ~/.claude)
    OpenCode                → $XDG_CONFIG_HOME/opencode/.ponytail-active
TRANSITIONS:
    SessionStart    → setMode(resolved default)
    /ponytail <lvl> → setMode(lvl)
    stop/normal     → clearMode() / off
READERS:
    injection builder (next turn/session) → reads mode → filters ruleset
    statusline script → reads mode → prints badge
```

### Enforcement
- Best-effort writes (`setMode` is wrapped so a write failure doesn't block the hook, `ponytail-activate.js:33-37`) — the flag is a convenience, not a hard gate.
- Tested: `tests/*.test.js` cover hooks and adapters; a Windows-PowerShell regression test guards the statusline read (framework report:186, issue #19).
- pi variant uses session-entry persistence instead, unit-tested via `resolveSessionMode`.

### Variations
- **Flag-file hosts** (Claude/Codex/Copilot/OpenCode): a literal `.ponytail-active` file, location host-sniffed.
- **Session-entry host** (pi): mode stored as a `ponytail-mode` custom session entry, resolved by scanning entries newest-first (`pi-extension/index.js:17-30`).
- **Stateless instruction tiers** (Cursor/Windsurf/Gemini/etc): no mode state at all — always-on at the single rule level, no `/ponytail` levels.

## Cross-References

### Relies On Assumptions
- Mode must survive across process/turn boundaries that share no memory.
- Each host has its own plugin-data location convention a portable plugin must respect.
- A one-word flag file is sufficient state (no richer structure needed).

### Protected By Interceptions
- The best-effort write wrapper prevents a flag-write failure from blocking session start.

### Composes With Patterns
- `ponytail--organizational--shared-context-injection-builder` (the consumer of the mode the flag holds)
- `ponytail--cognitive--default-to-constraint-under-uncertainty` (when the flag is absent/unreadable, readers default to `full`)
- `ponytail--organizational--layered-fallback-ruleset-redundancy` (same fail-safe philosophy for state)

### Instances Across Frameworks
- **ai-sdlc** `ai-sdlc--behavioral--read-before-write-task-validation.md` reads a `.active-task` file as cross-process state — a structurally identical flag-file coordination, applied to task identity rather than mode.
- **prd-taskmaster** `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state.md` — richer persisted state; ponytail's is deliberately one word.

### Theory Linkage
Serves a **cross-component coordination theory** (persist the minimal state needed to keep set-ters and read-ers in sync across processes/turns) and reflexively the **economy-of-output theory** (the simplest persistence that works — a one-word file, not a config schema).

## Economic Attributes
- **Cost Tier**: low — a single small file read/written per relevant event.
- **When to Skip**: instruction-only tiers (Cursor/Windsurf/Gemini) skip mode state entirely; `off` clears the flag.
- **Tradeoff**: gains persistent, cross-process mode coordination at near-zero cost; the host-sniffing adds a little branching complexity to stay portable.
