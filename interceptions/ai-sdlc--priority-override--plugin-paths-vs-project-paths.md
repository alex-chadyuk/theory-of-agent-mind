# Interception: Plugin Paths Authoritative for Plugin-Installed Users; Project Paths Fallback

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: priority-override
- **Target Failure Mode**: Configuration drift between plugin-installed and dogfood-only users — the same hook script can exist in two places (`ai-sdlc-plugin/hooks/` and `.claude/hooks/`), and without a precedence rule the wrong one would fire
- **Delivery Mechanism**: implicit precedence via `$CLAUDE_PROJECT_DIR` resolution in `.claude/settings.json` + the plugin manifest taking priority for plugin-installed users
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: knowledge-base/frameworks/ai-sdlc.md (Notes and Caveats)
- **Lines**: 476
- **Quote**:
> **Discrepancy between docs and implementation**: the project-side `.claude/skills/ai-sdlc-governance/SKILL.md` claims hook scripts live at `.claude/hooks/enforce-blocked-actions.sh`, but most enforcement actually lives at `ai-sdlc-plugin/hooks/`. The project-side `.claude/hooks/` only carries a partial mirror (`collect-tool-sequence`, `enforce-blocked-actions`). For plugin-installed users, the plugin paths are authoritative; for non-plugin users, `.claude/settings.json` proxies to the plugin's hook scripts via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/`.

- **File**: ai-sdlc/.claude/settings.json (referenced in framework report)
- **Quote**: hooks point at `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh`

## The Interception

### Trigger
A hook event fires (SessionStart, PreToolUse, etc.). The Claude Code harness resolves which hook script to run.

### Redirect
For plugin-installed users:
- Plugin manifest's hook entries take precedence.
- Plugin paths (`ai-sdlc-plugin/hooks/`) are authoritative.

For non-plugin users (dogfood):
- Project-side `.claude/settings.json` proxies to the same plugin scripts via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh`.
- The plugin scripts are still the source of truth; the project just wires them differently.

For users with both:
- The plugin manifest wins (richer event surface — SessionStart, SubagentStart, PreToolUse, PostToolUse, Stop, PermissionRequest).
- `.claude/settings.json` re-wires only the subset needed for non-plugin fallback.

### Mechanism
- Plugin's `.claude-plugin/plugin.json` declares the full hook surface.
- Project's `.claude/settings.json` declares a subset (SessionStart, PreToolUse Bash, PostToolUse, PermissionRequest Bash matcher) that points at the plugin scripts via `$CLAUDE_PROJECT_DIR`.
- The plugin scripts are the single implementation; the two configurations just differ in WHICH hooks reference them.

## Failure Mode Analysis

### What Goes Wrong Without This
Without a clear precedence:
- Plugin-installed user has both the plugin's hook AND the project's hook firing. Same script runs twice. PreToolUse hook denies twice, producing duplicate `permissionDecisionReason` messages. Worst case: race conditions on the deferred-coverage-check Stop hook.
- Non-plugin user has only the project's partial mirror. Misses SessionStart governance injection, version-check banner, subagent-start tighter context.

### How Common Is This Failure
Common configuration drift in any plugin-aware framework. The framework's solution is to declare plugin paths authoritative and have the project paths *proxy* rather than duplicate.

### Model Specificity
N/A — this is a configuration precedence concern.

## Layering

### Layer Depth
Meta-priority-override: a layer-of-truth declaration that affects every interception described in the hooks. Without this rule, the entire `blockedActions` and `blockedPaths` enforcement would have ambiguous origin.

### Related Interceptions
- All hook-based interceptions (enforce-blocked-actions, permission-check, session-start, subagent-start, deferred-coverage-check, check-plugin-version, collect-tool-sequence)

### Guards Pattern
Guards the consistent-enforcement-across-install-modes pattern. Ensures plugin-installed and dogfood users see the same behaviour from the same scripts.

### Based On Assumption
Configuration duplication is fragile; the framework prefers a single implementation with multiple proxy entry points over two implementations in sync.

## Effectiveness

### Evidence of Effectiveness
- The project's `.claude/settings.json` deliberately points at `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh` — a single source of truth.
- Hermetic tests for each hook live alongside the plugin scripts.
- The framework report explicitly articulates this rule under "Notes and Caveats."

### Potential Weaknesses
- The discrepancy between `.claude/skills/SKILL.md`'s documented hook paths and the actual locations is noted as a "discrepancy" — operators may be confused.
- The proxy pattern requires `$CLAUDE_PROJECT_DIR` to be set; if not, the project paths fall back to nothing.

### Comparable Approaches
Spec Kit has analogous extension-vs-project precedence. AI-SDLC's distinction is the explicit "plugin authoritative, project proxies" pattern with a single implementation.

## Theory Linkage

Supports **externalization-theory** in the prosthetic-cognition direction: hook scripts are the externalised governance state, and the precedence rule keeps that externalisation singular. Supports **compliance-theory** structure-based by encoding precedence as configuration architecture rather than declaration.
