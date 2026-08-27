# Assumption: External Prompt Injection / Malicious Input Is Out of Scope

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 1-1080 (entire file)
- **Quote**:
> (No prompt-injection scanning, no input sanitization on user-provided answers, no validation of values that flow into shell commands besides type-checking via argparse, no path-traversal defenses on `--input <path>` arguments, no rate-limiting on script invocations.)

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 257-261 — `cmd_validate_prd` reads `Path(args.input)` directly with no path-traversal check; an `--input ../../etc/passwd` would be honored.
- **File**: prd-taskmaster/script.py, Lines 607-624 — `cmd_backup_prd` uses `shutil.copy2` on a user-controlled `args.input`; no defense against path traversal or symlink shenanigans.
- **File**: prd-taskmaster/script.py, Lines 633-662 — `cmd_log_progress` accepts arbitrary `args.title` / `args.duration` / etc., interpolates them into markdown without escaping. Markdown injection trivially possible (e.g., title containing `$(curl evil)` is fine but title with code-fences could break formatting; not security-critical but illustrative of zero input hygiene).
- **File**: prd-taskmaster/SKILL.md, prd-taskmaster/SKILL.md.pre-codify — neither file mentions prompt injection, untrusted input, or supply-chain threats. The README/CONTRIBUTING/SECURITY do not exist as a SECURITY.md.
- **File**: prd-taskmaster/.taskmaster/scripts/security-audit.py — the *security* tool itself does not scan for injection patterns (it scans only for category presence).

## The Assumption

PRD-Taskmaster has no defenses against prompt injection, no input sanitization on user-controlled paths, no path-traversal protection, no constraint on what the agent can pass through `--input` flags, and no scanning for untrusted content in the PRD source. By absence, the framework asserts that (a) the user is benign, (b) the host environment is trusted, (c) external adversarial inputs are out of scope, and (d) supply-chain attacks (e.g., compromised Taskmaster MCP/CLI, compromised install.sh fetched from GitHub via curl-pipe-bash) are not a concern this framework will defend against.

## Why This Is an Assumption

This is the explicit threat-model boundary. A framework that took external adversaries seriously would (a) sanitize file paths, (b) refuse to operate on paths outside the project tree, (c) scan the PRD for embedded instruction injections that could leak via Taskmaster's `parse_prd`, (d) check signatures on downloaded scripts. PRD-Taskmaster's `install.sh` even invites curl-pipe-bash usage from `raw.githubusercontent.com` (install.sh:5, 111) — accepting MITM/repo-compromise risk as the user's problem. Compared to peer frameworks (BMAD's prompt-injection-mention, GSD's prompt-injection scanning), PRD-Taskmaster is at the permissive end.

## Implications

- An adversarial PRD content (planted in `.taskmaster/docs/prd.md` by a compromised dependency, or crafted by an attacker who can write to the repo) propagates verbatim through Taskmaster into the executing agent. There is no defense.
- A path-traversal attack via `script.py validate-prd --input ../../some/private/file` would let the agent read files outside the project. The validator emits the contents as scoring detail.
- The 5 runtime utilities have no integrity-checking when generated; an attacker who can write to `~/.claude/skills/prd-taskmaster/script.py` controls the embedded Python that gets installed into every host project.
- A user who curl-pipes `install.sh` accepts (a) GitHub-account-compromise risk, (b) DNS-spoofing risk, (c) raw.githubusercontent caching risks.
- The framework's threat model is structurally consistent with BMAD's (agent is the primary adversary), not with GSD's or Claude Code's (which both invest in external-adversarial defenses).

## Dependencies and Conflicts

### Depends On
- The user does not paste adversarial PRD content.
- The host environment (filesystem, MCP servers, Taskmaster) is trustworthy.
- Supply-chain attacks on the framework's own install pipeline are out of scope.
- Inputs to script.py are agent-generated, not adversary-controlled.

### Conflicts With
- Frameworks with explicit prompt-injection scanning (Claude Code, GSD).
- Frameworks with path-traversal defenses (most modern shell wrappers).
- Multi-tenant / shared-infrastructure deployments where the user is not the only actor.

### Related Patterns
- Pattern-scan-driven security audit (what the framework DOES include) is upstream-of-deployment, not at-input-time.

### Related Interceptions
- None — there are zero interceptions targeting external adversarial input. This absence is the defining trait of the threat model.

### Theory Linkage
- **threat-model / external-adversarial**: explicitly out of scope.
- **threat-model / agent-adversarial**: dominates — the framework's threat-modeling budget goes to internal-LLM threats (rationalizations, lying-about-completion).
- **error-theory** (psychological): this clarifies that the framework's failure model is psychological-LLM, not adversarial-environment.
