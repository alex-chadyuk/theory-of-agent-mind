# Assumption: Environment Hostility Is Handled Only at the Tooling Layer (Silent-Fail Everywhere)

## Metadata
- **Framework**: Ponytail
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: hooks/hooks.json
- **Lines**: 9
- **Quote**:
> "command": "command -v node >/dev/null 2>&1 && node \"${CLAUDE_PLUGIN_ROOT}/hooks/ponytail-activate.js\" || exit 0",

### Supporting Evidence
- **File**: hooks/ponytail-config.js, Lines 66-74 — config read wrapped in try/catch that silently falls through on missing/invalid file.
- **File**: hooks/ponytail-instructions.js, Lines 80-85 — SKILL.md read wrapped in try/catch falling back to a hardcoded ruleset.
- **File**: .opencode/plugins/ponytail.mjs, Lines 27-33 — `readMode` falls back to default on any read error.
- **File**: .opencode/plugins/ponytail.mjs, Lines 41-43 — `log` swallows all client errors: `try { ... } catch (e) {}`.

## The Assumption

The framework assumes the *execution environment* is hostile in mundane, non-malicious ways — node missing from PATH, config file absent or corrupt, skill file unreadable, logging client broken — and defends against all of these by *silent-failing*: gate on presence, exit 0, try/catch with a fallback, swallow errors. This defense lives *entirely* at the tooling layer (hooks/plugins/config). The agent ruleset itself assumes a benign environment; only the infrastructure that *loads* the ruleset is hardened against a broken host.

## Why This Is an Assumption

This is a specific, bounded threat model: the environment is unreliable but not adversarial — things are *missing or broken*, not *malicious*. The pervasive silent-fail pattern (every external dependency wrapped to never throw) encodes the belief that a broken environment must never break the user's session, only degrade ponytail's features. A framework with a different assumption would fail loudly to surface the broken environment, or would treat environment faults as security signals. Ponytail's choice — fail silently, fall back, never error on the user's prompt — assumes that the cost of a noisy/blocking failure exceeds the cost of silently doing less, and that environment faults are accidents to be tolerated, not threats to be reported.

## Implications

- Every external interaction (PATH lookup, file read, config parse, logging) has a silent fallback; nothing in the tooling can throw into the user's session.
- The threat handling is *infrastructure-only* — the agent's behavioral rules assume a working, benign environment.
- Failures are invisible by design, which trades robustness for diagnosability (a user may not know ponytail silently degraded).
- This is distinct from external-adversarial defense (absent) and agent-adversarial defense (the ruleset's whole job): a third, narrow layer for *accidental* environment faults.

## Dependencies and Conflicts

### Depends On
- The node-degrades-gracefully assumption (the canonical instance of this pattern)
- A floor of behavior (always-on AGENTS.md / thin copies) exists when tooling silently fails

### Conflicts With
- A fail-loudly stance that surfaces broken environments to the user
- Treating environment anomalies as adversarial signals

### Related Patterns
- Layered-fallback context-injection (SKILL.md → fallback string → always-on file)
- Silent-fail / graceful-degradation organizational pattern

### Related Interceptions
- `getFallbackInstructions` is the interception that preserves the constraint when the environment breaks the primary load path

### Theory Linkage
- Reflects an environment-as-imperfect-but-benign theory: the deployment surface is flaky, so the framework optimizes for never-make-it-worse, not for guaranteed-on and not for threat-detection.
