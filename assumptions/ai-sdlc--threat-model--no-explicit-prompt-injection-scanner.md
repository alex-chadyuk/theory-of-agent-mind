# Assumption: Prompt-Injection Defence Lives at Bridge Boundaries, Not as a Repo-Wide Scanner

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/hooks/enforce-blocked-actions.js`
- **Lines**: 1-16 (header docstring describing scope)
- **Quote**:
> Enforces governance from .ai-sdlc/agent-role.yaml across three tool families:
>
> 1. **Bash** — checks `tool_input.command` against `blockedActions` patterns.
> 2. **Write / Edit** — checks `tool_input.file_path` against `blockedPaths` globs
>    (relative to project root). Paths outside the project root are denied unless
>    they fall under `permittedExternalPaths` declared in the active task's
>    frontmatter (active task = `AI_SDLC_ACTIVE_TASK_ID` env var).

(Note: the docstring enumerates the hook's defences and does NOT include prompt-injection scanning of read content.)

### Supporting Evidence
- The prompt-injection defence in AI-SDLC lives entirely in the Codex bridge agents (`code-reviewer-codex.md`, `test-reviewer-codex.md`) via the `<REVIEW_INPUT>` data-fence and the `-s read-only` sandbox flag.
- No `pre-prompt-injection-scan.js` exists anywhere in `ai-sdlc-plugin/hooks/`.
- Get-shit-done (per the framework analyst notes in `taxonomy.md` changelog) ships a prompt-injection scanner. AI-SDLC does not.

## The Assumption

AI-SDLC implicitly assumes that prompt-injection defence is best located at the **bridge boundaries** where external content enters the model (specifically, the Codex bridge that ingests diff content), not as a repo-wide read-time scanner. The framework provides NO hook that scans Read tool outputs, no MCP middleware that filters strings, no prompt-injection regex anywhere in the codebase. The defence is concentrated at exactly one architectural boundary: the Codex bridge agent that wraps diff content in `<REVIEW_INPUT>` tags.

## Why This Is an Assumption

This is an `implicit-absence` — the framework reveals its threat model not by what it scans, but by what it doesn't. Get-shit-done (GSD) ships an explicit prompt-injection scanner as a security countermeasure; AI-SDLC does not. The framework's bet: the only point at which adversarial content enters AI-SDLC's pipeline is the Codex bridge (which reads diff content into its prompt context). Everywhere else — Read calls on internal files, MCP tool outputs, hook-injected context — the source is trusted. The framework's `review-policy.md` Trust Boundaries section formalises this: trusted inputs include `.ai-sdlc/*.yaml`, hardcoded constants, environment variables, our own hook outputs; untrusted inputs include issue titles, PR bodies, agent output. The absence of a scanner is a calibrated bet: the framework prefers bounded, semantically-rich defences at known boundaries over broad-spectrum content scanning.

## Implications

- `enforce-blocked-actions.js` is named for what it *blocks* (actions, paths) — not what it *scans* (content). There is no string-content matching anywhere in the hook.
- The Codex bridge's `<REVIEW_INPUT>` fence is the *only* prompt-injection defence in the framework.
- The framework's trust model is binary by source: trusted MCP outputs vs. untrusted external content — not graded by content.
- If a future scenario brings adversarial content into a non-bridge surface (e.g., an MCP tool that streams a user-submitted issue body into the developer agent's prompt), the framework would need a new defence — the current architecture doesn't generalise.
- This is the framework's main divergence from GSD's "every input gets scanned" posture.

## Dependencies and Conflicts

### Depends On
- The Codex bridge being the only place adversarial content enters.
- The trust-by-source model being correct (e.g., that `.ai-sdlc/*.yaml` is genuinely curator-only).

### Conflicts With
- GSD's "prompt-injection scanner everywhere" pattern.
- Any future flow that ingests user-submitted content into agent prompts outside the bridge.

### Related Patterns
- Defence-at-bridge-boundary pattern.
- Trust-by-source binary model (vs. graded content scanning).
- No-content-scanning-in-hooks pattern.

### Related Interceptions
- The `<REVIEW_INPUT>` data-fence in the Codex bridge IS the only prompt-injection interception.
- The `-s read-only` sandbox flag is the runtime backstop.

### Theory Linkage
Linked to the **threat-model** (external-adversarial): the framework chooses concentrated defence at known boundaries over diffuse repo-wide scanning. Linked to the **economic theory**: scanning every Read output would be high-cost (latency + false-positive churn); bridge-boundary defence is cheap and proportionate to the real attack surface.
