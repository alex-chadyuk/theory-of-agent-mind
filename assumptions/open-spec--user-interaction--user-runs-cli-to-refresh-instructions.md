# Assumption: Users Will Manually Re-Run a CLI to Keep Agent Instructions Up to Date

## Metadata
- **Framework**: OpenSpec
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 144-156
- **Quote**:
> ## Updating OpenSpec
>
> **Upgrade the package**
>
> ```bash
> npm install -g @fission-ai/openspec@latest
> ```
>
> **Refresh agent instructions**
>
> Run this inside each project to regenerate AI guidance and ensure the latest slash commands are active:
>
> ```bash
> openspec update
> ```

### Supporting Evidence
- **File**: README.md, line 99 — "If you want the expanded workflow (`/opsx:new`, `/opsx:continue`, `/opsx:ff`, `/opsx:verify`, `/opsx:bulk-archive`, `/opsx:onboard`), select it with `openspec config profile` and apply with `openspec update`." — Even feature opt-in is via CLI.
- **File**: src/core/init.ts (per Phase 1 framework report, ~28 KB) — `openspec init` is the install path, not `npm install` magic.
- **File**: src/core/update.ts (per Phase 1 framework report, ~26 KB) — `openspec update` is a substantial implementation, not a simple version bump check.
- **File**: scripts/postinstall.js, line 73 — "Tip: Run 'openspec completion install' for shell completions" — even completions are user-triggered, not automatic.
- **File**: src/core/profile-sync-drift.ts (per Phase 1 framework report) — drift detection only *warns*; resolution requires `openspec update`.
- **File**: README.md, line 91-95 — initial onboarding is "cd your-project / openspec init" — manual CLI invocation.

## The Assumption

OpenSpec assumes its users are CLI-comfortable enough to run terminal commands at well-defined moments: `openspec init` (setup), `openspec update` (upgrade or feature opt-in), `openspec config profile` (capability tier), `openspec completion install` (shell completion), `openspec feedback` (submit feedback). The framework does not auto-update agent instructions, does not run as a daemon, does not patch the user's host config without invocation. Even when the framework detects drift, it surfaces a warning and waits for the user to run `openspec update`.

## Why This Is an Assumption

A framework with a different user model would either: (a) auto-update on package install via postinstall hooks (BMAD does some of this; OpenSpec's `scripts/postinstall.js` deliberately just prints a tip), (b) embed itself as a daemon that watches for drift, or (c) target less-CLI-comfortable users by hiding the CLI entirely behind an IDE extension. OpenSpec is committed to the explicit-CLI-invocation model, which means it implicitly targets developers who think of CLI commands as a reasonable interface — engineers, not designers, not PMs, not tech-curious end users.

## Implications

(1) **Onboarding requires terminal literacy.** "`cd your-project && openspec init`" is the very first user-facing instruction. (2) **Updates can silently lag.** A user who upgrades the npm package but forgets `openspec update` continues running the old skill content; the framework provides drift detection (`profile-sync-drift.ts`) but does not enforce. (3) **Profile / delivery / workflow filters are CLI-managed.** The capability surface (which workflows are installed, whether to emit skills/commands/both) is per-project CLI configuration. There is no UI dashboard. (4) **The `openspec view` interactive dashboard exists but is opt-in** (`src/core/view.ts` per Phase 1 report), reinforcing that CLI-first is the default and visualization is an extra. (5) **Multi-project users must run `openspec update` per project** — the framework deliberately scopes installs to the project directory rather than going global, which assumes users will manage that fan-out themselves.

## Dependencies and Conflicts

### Depends On
- The user has a terminal, knows how to use it, and remembers to run periodic upgrades.
- Node.js ≥20.19.0 is available (`package.json` engines field).
- The user adopts good "context hygiene" (see `open-spec--llm-behavior--user-must-defend-against-context-rot.md`) — the same expectation of self-discipline.

### Conflicts With
- BMAD's deeper integration into the host platform (some BMAD distros run hooks).
- IDE-only or chat-only frameworks designed for users who never touch a terminal.
- Frameworks that auto-install per-project state via hooks rather than user-invoked CLIs.

### Related Patterns
- User-invoked-CLI-as-authoritative-event pattern (init, update, config profile)
- Drift-detect-but-don't-auto-correct pattern (profile-sync-drift.ts warns, doesn't update)
- Per-project config + global config (XDG-compliant)

### Related Interceptions
- The postinstall script's "Tip: Run 'openspec completion install' for shell completions" (scripts/postinstall.js:73) is a soft nudge that respects this assumption — it tells, doesn't do.

### Theory Linkage
- Likely supports an Autonomy Theory positioned toward `constant-oversight` for state mutations: the framework refuses to auto-mutate a user's project even when it detects drift.
- Connects to a Compliance Theory toward `structure-based` (CLI as the only sanctioned channel) without persuasion-style nagging.
- Reinforces an Externalization Theory toward `prosthetic-cognition`: the project's "OpenSpec state" lives in `.claude/skills/`, `.cursor/skills/`, etc. — files only `openspec update` writes.
