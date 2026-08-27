# Assumption: External Adversarial Threats Are Out of Scope

## Metadata
- **Framework**: OpenSpec
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 184-192
- **Quote**:
> <details>
> <summary><strong>Telemetry</strong></summary>
>
> OpenSpec collects anonymous usage stats.
>
> We collect only command names and version to understand usage patterns. No arguments, paths, content, or PII. Automatically disabled in CI.
>
> **Opt-out:** `export OPENSPEC_TELEMETRY=0` or `export DO_NOT_TRACK=1`

### Supporting Evidence
- **File**: src/telemetry/index.ts (per Phase 1 framework report) — `trackCommand / shutdown` only logs command names, no args, no content. The framework's only "external" channel is telemetry, and even that is sanitized.
- **File**: No `SECURITY.md` exists at the OpenSpec root. (Compare BMAD which ships a SECURITY.md acknowledging prompt injection.) Verified via `Glob` search across the OpenSpec root.
- **File**: src/core/templates/workflows/feedback.ts, lines 33-39 — anonymization rules ("Replace file paths with `<path>` ... Replace API keys, tokens, secrets with `<redacted>` ... Replace company/organization names with `<company>`") protect against the *user* leaking secrets to the public OpenSpec issue tracker. This is privacy-against-self, not defense-against-attacker.
- **File**: No prompt-injection scanning in the workflow templates. The `<context>` and `<rules>` are injected from `openspec/config.yaml` — a *user-authored* file. There is no validation that these don't contain prompt-injection-style content.
- **File**: src/core/legacy-cleanup.ts, lines 478-510 — the closest thing to a security stance: "Config files like CLAUDE.md, AGENTS.md are NEVER deleted." This protects user content *from the framework*, not from external attackers.
- **File**: src/core/parsers/requirement-blocks.ts (per Phase 1 framework report) — parses delta specs but doesn't sanitize, doesn't validate against attacker patterns. Trust boundary is "this is your own openspec/ directory."

## The Assumption

OpenSpec assumes external adversarial threats — prompt injection, malicious input from third parties, supply-chain attacks, network attackers — are out of scope. There is no SECURITY.md, no prompt-injection scanner, no input validation tier, no sandboxing layer. The framework operates within the user's project directory and trusts everything inside it (including `openspec/config.yaml` content, delta specs, and codebase contents) as cooperative. The only sanitization in the codebase is the `feedback.ts` anonymization for outgoing public-issue submissions — protecting the *user* from accidentally leaking secrets, not protecting the framework from incoming attacks.

## Why This Is an Assumption

A framework with an external-adversarial threat model would invest in: (a) prompt-injection scanning of external inputs (gsd-planner does this — `bmad--threat-model--prompt-injection-is-in-scope.md` is the BMAD analog), (b) sandboxed execution of agent-generated code, (c) signed/checksummed schema distribution, (d) privilege restrictions on shell-out paths. OpenSpec does none of these. The implicit boundary is "the user owns the openspec/ directory and the repo; whatever is in there is trusted." This is a viable position for a solo-developer tool, but it is a *choice* not a default — and one that becomes increasingly fragile if OpenSpec is used in CI, multi-tenant environments, or with third-party schemas.

## Implications

(1) **Community schemas are an implicit trust delegation.** `docs/customization.md#community-schemas` mentions third-party schema bundles (e.g., the documented `superpowers-bridge`). A malicious community schema could inject arbitrary instructions into every artifact request via the schema's `instruction` field. There is no schema signature verification. (2) **Project `openspec/config.yaml` is a prompt-injection vector.** The `<context>` and `<rules>` fields are injected verbatim into every artifact instruction. A malicious commit to `openspec/config.yaml` could embed adversarial prompts that travel through every subsequent agent invocation. (3) **The CLI's JSON output is trusted.** Workflow skills parse `openspec status --json` without integrity checks. If an attacker had write access to the binary or PATH, they could inject arbitrary JSON. (4) **The framework actively defends against the *user* and the *agent*** but explicitly trusts the *project content*. This is the inverse of typical threat models. (5) **Telemetry's privacy posture** ("anonymous, command names only, CI-disabled") is conscientious, but it's the only nod to outward-facing concerns; inbound attack surfaces aren't addressed.

## Dependencies and Conflicts

### Depends On
- The user is the only writer to their `openspec/` directory.
- Schema sources (built-in, project-local, user-global, community via Git) are trusted-by-source.
- The host platform handles inbound attacks (e.g., Claude Code's outer security model) — OpenSpec inherits whatever the host provides.
- `openspec/config.yaml` is reviewed in code review like any other code change.

### Conflicts With
- gsd-planner's `gsd--threat-model--prompt-injection-defense.md` (security-countermeasure type interceptions for adversarial input).
- BMAD's SECURITY.md acknowledging prompt injection.
- Multi-tenant frameworks where each project is a potential attacker.
- Compliance-driven environments (HIPAA, SOC2) requiring documented threat models.

### Related Patterns
- Trust-the-project-content (entire openspec/ directory is privileged)
- User-protection-against-self (feedback anonymization)
- Agent-as-primary-threat (this is what OpenSpec *does* defend against)

### Related Interceptions
- The notable absence of prompt-injection countermeasures is itself the data point.
- "Config files like CLAUDE.md, AGENTS.md are NEVER deleted" (legacy-cleanup.ts:481) is the closest thing to a security guardrail, and it defends against framework-as-attacker (see `open-spec--threat-model--user-content-protection-from-framework.md`).

### Theory Linkage
- Reinforces a Threat Model that is overwhelmingly `agent-adversarial` rather than `external-adversarial` — OpenSpec mirrors BMAD's threat focus but with gentler framing.
- Connects to an Autonomy Theory toward `graduated-autonomy` *given trusted inputs*; the framework would have to recalibrate substantially under an adversarial-input model.
