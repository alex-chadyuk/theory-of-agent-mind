# Assumption: The Operator Is Technical and Operates a TypeScript/pnpm Stack

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Testing" section
- **Quote**:
> - Run `pnpm build && pnpm test && pnpm lint && pnpm format:check` before pushing.
> - `.husky/pre-push` is the canonical gate; local pre-flight makes it a no-op.
> - Hook scripts (`ai-sdlc-plugin/hooks/*.js`) use Node built-in `node --test`. Orchestrator + MCP server use Vitest.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md`, "Code Style" section
> TypeScript strict, ESM. Prettier + ESLint. No premature abstractions — three similar lines beat one wrong abstraction.

- **File**: pnpm-workspace.yaml, package.json, codecov.yml, commitlint.config.mjs, eslint.config.mjs, .prettierrc.json, tsconfig.base.json — the toolchain is uniformly opinionated.

- **File**: framework report Coverage check, etc. — all gates assume Node + pnpm + Vitest.

## The Assumption

The framework takes for granted that the operator runs a TypeScript / pnpm / Vitest / Husky / ESLint / Prettier stack, understands `gh` CLI, can read JSON envelopes, and can interpret error output from `node --test`. This is encoded throughout the framework — hooks shell out to `pnpm`, the pre-push chain calls `./scripts/check-*.sh` bash scripts with `set -euo pipefail`, the agent prompts reference `pnpm test:coverage` by name, the slash-command bodies use bash heredocs and `jq` for JSON parsing.

## Why This Is an Assumption

The framework could have abstracted these assumptions away — adapter pattern for test runners, language-agnostic gates, no shell scripts — but it doesn't. The SDKs (`sdk-go/`, `sdk-python/`, `sdk-typescript/`) are *vendor-neutral spec implementations*, not adapter shims for the operator's local toolchain. The reference plugin assumes a JS/TS environment. Adopters in other languages must either implement the spec themselves or adopt the JS toolchain. This is `strong-default` because the spec abstracts these (the framework can in principle be reimplemented on any stack) but the *shipped reference* hardcodes them.

## Implications

- The operator is expected to handle `pnpm` failures directly — no abstraction layer translates pnpm errors into framework-agnostic guidance.
- Pre-commit and pre-push hooks shell out to `pnpm build && pnpm test && pnpm lint && pnpm format:check` — operators on non-pnpm stacks must rewrite these.
- The DSSE attestation signing uses Node's ed25519 crypto via `scripts/init-signing-key.mjs` — no language-agnostic signing path is shipped.
- Adopters must understand JSON envelope contracts (developer's return shape, reviewer's verdict shape) — the framework treats this as basic technical literacy.
- The TUI is an Ink-based React-in-the-terminal app — assumes the operator is comfortable with a TUI rather than only a web UI.

## Dependencies and Conflicts

### Depends On
- Operators having Node 20+ and pnpm 9+ installed.
- Operators understanding conventional commits, ESLint configs, and Vitest output.

### Conflicts With
- The Charter's DP-5 ("Tool-agnostic via adapters") if read literally — the *spec* is tool-agnostic but the *reference plugin* is not.
- Operators using non-pnpm package managers in JS projects (npm, yarn, bun).

### Related Patterns
- Reference-implementation-is-opinionated pattern (spec is neutral; reference is JS/TS).
- Bash + Node + pnpm + Husky as the de-facto adopter toolchain.

### Related Interceptions
- The `session-start.js` hook detects missing `@vitest/coverage-v8` and emits a setup warning — calibrating for the specific toolchain expectation.
- `.env` parse-error detection (spaces in keys, unbalanced quotes, leading bullets) calibrates for shell-environment hygiene.

### Theory Linkage
Linked to the **specification theory**: the spec is formal and language-neutral, but the lived reference implementation is tightly coupled to a specific operator technical profile. Linked to the **autonomy theory**: a less-technical operator could not run AI-SDLC autonomously — the framework's autonomy assumptions rely on operator technical depth.
