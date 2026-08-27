# Assumption: Node Is Available for Hooks but Its Absence Must Degrade Gracefully

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/hooks.json
- **Lines**: 9-10, 22-23
- **Quote**:
> "command": "command -v node >/dev/null 2>&1 && node \"${CLAUDE_PLUGIN_ROOT}/hooks/ponytail-activate.js\" || exit 0",
> "commandWindows": "if (Get-Command node -ErrorAction SilentlyContinue) { node \"$env:CLAUDE_PLUGIN_ROOT\\hooks\\ponytail-activate.js\" }",

### Supporting Evidence
- **File**: README.md, Lines 74 — "so `node` needs to be on your PATH (note for Nix/nvm users: it must be on the non-interactive shell's PATH). If it isn't, the skills still work, the always-on activation just stays quiet instead of erroring on every prompt."
- **File**: hooks/ponytail-config.js, Lines 66-74 — config-file read is wrapped in try/catch that falls through silently on missing/invalid file.
- **File**: hooks/ponytail-instructions.js, Lines 80-85 — `getPonytailInstructions` falls back to a hardcoded ruleset if SKILL.md can't be read.
- **File**: .opencode/plugins/ponytail.mjs, Lines 27-33, 41-43 — `readMode` falls back to default mode on read error; `log` swallows all client errors.

## The Assumption

The tooling layer assumes a Node runtime is present on the host's non-interactive PATH so the lifecycle hooks can run — but it assumes equally that this presence is *not guaranteed*, and engineers a silent, non-erroring degradation everywhere it could fail. The hooks self-gate on `command -v node`, exit 0 on absence, fall back to a hardcoded ruleset if the skill file is unreadable, and swallow config-parse and logging errors. The design assumption is: the constraint is best-effort infrastructure that must never break the user's session, and partial functionality (skills without auto-activation) is acceptable.

## Why This Is an Assumption

Most plugin frameworks hard-require their runtime and error loudly when it's missing. Ponytail makes the opposite bet: that breaking a user's prompt loop is worse than silently losing the auto-activation feature. This encodes a belief that (a) the framework is an *enhancement*, not a hard dependency of the user's workflow, and (b) the user-facing cost of a noisy failure (an error on every prompt) outweighs the cost of the feature silently not working. A framework that believed its constraint was essential would fail loudly to force the user to fix their PATH.

## Implications

- The framework can be installed on hosts without Node and simply do less, rather than refuse to run.
- Silent degradation makes failure invisible — a user may believe ponytail is active when only the thin always-on copy (or nothing) is loaded.
- Two layers of fallback exist for the ruleset itself: SKILL.md → hardcoded `getFallbackInstructions` → (no hook) the always-on AGENTS.md / thin copies.
- This is the framework's only meaningful environment-adversarial handling, and it lives entirely at the tooling layer, not in the agent ruleset.

## Dependencies and Conflicts

### Depends On
- The always-on context tier (AGENTS.md / thin copies) provides a floor of behavior even when hooks don't run

### Conflicts With
- A "hard dependency, fail loudly" stance common to orchestration frameworks
- The persistence clause's intent (always active) is undercut when hooks silently fail to inject

### Related Patterns
- Context-injection pattern with layered fallback (SKILL.md → fallback string → always-on file)
- Single-source-of-truth distribution lets thin copies serve as the no-hook floor

### Related Interceptions
- `getFallbackInstructions` (ponytail-instructions.js:39-69) is itself an interception: a degraded-but-present constraint when the runtime source is unreadable

### Theory Linkage
- Serves an environment-as-imperfect theory: the deployment surface is heterogeneous and partially broken, so the framework optimizes for never-make-it-worse rather than guaranteed-on.
