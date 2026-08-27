# Framework Report: AI-SDLC

## Metadata
- **Name**: AI-SDLC (full autonomous SDLC framework + Claude Code plugin)
- **Version**: monorepo root `package.json` does not pin a single framework version; the *spec* is `v1alpha1` (see `spec/spec.md`), the *plugin* manifest `ai-sdlc-plugin/.claude-plugin/plugin.json` declares `version: 0.8.1`, the *root* `.claude-plugin/marketplace.json` declares the same plugin at `0.8.1`, the *local-dev* `ai-sdlc-plugin/.claude-plugin/marketplace.json` declares `0.7.0`, the `orchestrator` package is `0.9.0`. Release coordination is via `release-please-config.json` / `.release-please-manifest.json`.
- **Source**: `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/` (local clone of `https://github.com/ai-sdlc-framework/ai-sdlc`)
- **Date Analyzed**: 2026-05-11
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

AI-SDLC is an open, vendor-neutral, CNCF-aligned governance specification + a reference Claude Code plugin + a Step 0-13 pipeline runtime + a long-running autonomous orchestrator that drives backlog tasks through the full SDLC with AI coding agents. The framework's organising thesis (`VISION.md`, "The Decision Engine") frames software development as a **series of well-framed decisions** that the framework executes deterministically; the operator is repositioned as a *decision steward* who frontloads open questions before dispatch rather than a code reviewer or implementer. The Charter (`CHARTER.md`) carries the same project through ten Design Principles (DP-1 "Separate WHAT from HOW" through DP-10) and explicitly excludes hosted services and model endorsements from scope.

### Theory of Agent Failure

The framework's documents and code converge on a small set of failure modes the design guards against. Each is named, traced to an artifact, and intercepted at a specific layer:

- **Agents under uncertainty mid-execution amplify errors downstream.** `VISION.md` §2 (the "cost-asymmetry argument"): "AI decisions made under uncertainty mid-execution are expensive and often wrong." Mitigation: the Definition-of-Ready gate (`RFC-0011`, `.ai-sdlc/dor-config.yaml`, `pipeline-cli/src/dor/`) refuses dispatch until open questions resolve.
- **Agents will run dangerous commands** (`gh pr merge`, `git push --force`, `gh pr close`, `git reset --hard`, `git branch -D`). Intercepted four ways simultaneously: agent prompts ("Hard rules — NEVER violate"), the SKILL document, the PreToolUse `enforce-blocked-actions.sh` hook (regex match → deny), the PermissionRequest `permission-check.sh` hook (second-layer deny), and the YAML `blockedActions` list in `.ai-sdlc/agent-role.yaml`.
- **Agents will write to out-of-scope paths** (`.github/workflows/**`, `.ai-sdlc/**`, sibling repos). Intercepted by the same PreToolUse hook against `blockedPaths` and `permittedExternalPaths` per-task allowlists; the worktree mutex (`pipeline-cli/src/runtime/worktree-mutex.ts`) prevents `.git/config.lock` races.
- **Agents will mark work done before it is verified.** The `.husky/pre-push` chain runs `check-coverage.sh` → `check-task-moved.sh` → `check-attestation-sign.sh` in load-bearing order; the developer subagent prompt repeats "A task is NOT done until you have committed, rebased, pushed, opened a PR" (`agents/developer.md`).
- **A single agent will both implement and approve its own work.** RFC-0010 §13 ("Cross-harness review") forbids `requiresIndependentHarnessFrom: implement` reviewers running on the implementer's harness; `verify-attestation.yml` enforces this server-side; the four reviewer variants (`code-reviewer`, `code-reviewer-codex`, `test-reviewer`, `test-reviewer-codex`) exist precisely to provide harness independence.
- **Agents drift on long horizons / lose context.** SessionStart + SubagentStart hooks inject governance context every turn; `agent-role.yaml`, `review-policy.md`, and `review-principles.md` are read by both hooks and the MCP server (`get_governance_context`, `get_review_policy` tools).
- **Subagents return prose where JSON is required.** `agents/developer.md` opens with a CRITICAL block on JSON-only output (witnessed AISDLC-70: prose stranded a valid commit); `validate-agent-output.ts` enforces the schema; the orchestrator runs one retry on contract violation (AISDLC-176).
- **Subagent prompt injection from untrusted diff content.** Codex bridge agents (`code-reviewer-codex.md`) treat diff content as data, fence it in `<REVIEW_INPUT>`, hard-rule against `--dangerously-bypass-approvals-and-sandbox`.
- **Long-running PRs block workers; merge-queue rebases invalidate `contentHashV3`.** The orchestrator failure-pattern catalogue (`.ai-sdlc/orchestrator-failure-patterns.yaml`, 9 named modes) gives each failure a budget + remediation; `contentHashV4` (per-file `{path, headBlobSha}`) was added in AISDLC-193.1 to survive sibling-PR rebases.
- **CI gets accidentally suppressed.** GitHub Actions silently skips ALL workflows when commits carry `[skip ci]`-family substrings; `scripts/check-skip-ci-marker.sh` enforces on push and `agents/developer.md` + the `execute` slash command body carry the paren-quoted-form warning.

### Theory of Agent Success

What the framework actively amplifies:

- **Deterministic execution of well-framed contracts.** Every CLI subcommand, MCP tool, and pre-push gate is mechanical and idempotent (e.g., `check-task-moved.sh` no-ops on re-run; `check-attestation-sign.sh` skips when the envelope-at-HEAD predicate holds). The phrase "mechanical → hook, never LLM" appears in the `.husky/pre-push` comment.
- **Parallelism via worktree isolation (Pattern C).** Each `/ai-sdlc execute` runs in `.worktrees/<task-id>/` with a per-worktree `.active-task` sentinel (`AISDLC-81`); the autonomous orchestrator dispatches multiple workers in parallel under a worktree mutex.
- **Multi-perspective review with independence.** Three parallel reviewers (`code`, `test`, `security`) optionally on independent harnesses; DSSE attestation envelopes (`contentHashV3` + `contentHashV4`) bind reviewer identity to file-level state.
- **Telemetry → pattern detection → proposed automation.** PostToolUse `collect-tool-sequence.js` writes `~/.claude/usage-data/tool-sequences.jsonl`; `/detect-patterns` runs the orchestrator's n-gram engine to propose new slash commands or hooks.
- **Versioned, auditable governance.** Every policy is a YAML resource (`apiVersion`, `kind`, `metadata`, `spec`) validated against a JSON Schema in `spec/schemas/`; conformance suite at `conformance/tests/v1alpha1/` exercises adopter implementations.
- **Cost-asymmetry leverage.** Frontload operator decisions cheaply (DoR Stage A is deterministic regex/link checks; Stage B is the only LLM call) so the AI executes a pre-resolved contract.

### Prescriptive vs. Advisory

Mixed but strongly prescriptive at the **enforcement** boundary, advisory at the **strategy** boundary.

- **Prescriptive (hard-blocking):** the PreToolUse `enforce-blocked-actions` regex + PermissionRequest `permission-check` deny pair; the three pre-push gates; the merge-queue rollup `ai-sdlc/pr-ready`; DSSE attestation verification; non-mergeable PRs without a valid envelope; `validateAgentOutput()` rejecting non-JSON developer returns.
- **Soft-mandatory (with operator override):** quality gates declare `enforcement: hard-mandatory | soft-mandatory | advisory`; soft-mandatory gates carry an `override: { requiredRole: maintainer }` clause (`.ai-sdlc/quality-gate.yaml`).
- **Advisory:** review-policy calibration (`.ai-sdlc/review-policy.md`); the autonomy ledger's promotion criteria (`spec/schemas/autonomy-policy.schema.json`); the seven review principles; the operator runbooks under `docs/operations/`.

The CLAUDE.md (`ai-sdlc/CLAUDE.md`, 20 KB) is the operator-facing manual and is *highly* prescriptive about workflow ("Always rebase", "Never merge PRs — only humans merge", "Never close issues or PRs", "Never force-push to main/master"); the agent-role.yaml + hooks then make those prescriptions technically enforced. RFCs are advisory until they reach `lifecycle: Implemented` and ship as code.

## Structure

### Directory Layout

```
ai-sdlc/
├── .ai-sdlc/                        — declarative governance state (read-only to agents)
│   ├── agent-role.yaml              — blockedActions, blockedPaths, role/goal/constraints
│   ├── autonomy-policy.yaml         — 6-level autonomy ladder + promotion/demotion criteria
│   ├── dor-config.yaml              — Definition-of-Ready evaluation mode + rubric
│   ├── orchestrator-failure-patterns.yaml  — 9 named failure modes with retry budgets
│   ├── pipeline.yaml                — declared pipeline stages + triggers
│   ├── quality-gate.yaml            — gate definitions (advisory/soft/hard)
│   ├── adapter-binding.yaml         — github adapter binding
│   ├── adapter-binding-backlog.yaml — backlog.md adapter binding
│   ├── trusted-reviewers.yaml       — ed25519 pubkeys for attestation verification
│   ├── review-policy.md             — calibration document loaded by review agents
│   ├── review-principles.md         — 7 durable principles
│   ├── review-exemplars.yaml        — exemplar findings
│   ├── attestations/                — DSSE envelopes per HEAD SHA
│   └── schemas/                     — schema files used at orchestrator startup
├── .claude/                         — project-side Claude Code config (in addition to plugin)
│   ├── settings.json                — secondary hooks (session-start, enforce-blocked-actions,
│   │                                  collect-tool-sequence, permission-check) pointing at
│   │                                  the plugin scripts via $CLAUDE_PROJECT_DIR
│   ├── commands/                    — detect-patterns.md, fix-pr.md (project duplicates)
│   ├── hooks/                       — collect-tool-sequence.{js,sh}, enforce-blocked-actions.{js,sh}
│   └── skills/ai-sdlc-governance/SKILL.md  — autoContext skill (loaded automatically)
├── .claude-plugin/marketplace.json  — top-level marketplace pointing at ./ai-sdlc-plugin
├── .github/workflows/               — 17 workflows (gate, review, attestation, route, triage,
│                                      slack, fix-ci, admit, sa-feedback, release, ci, dor-ingress,
│                                      verify-mcp-bundle, auto-rebase, auto-enable-auto-merge,
│                                      merge-queue-passthrough, ai-sdlc.yml)
├── .husky/                          — commit-msg, pre-commit, pre-push, post-rewrite
├── ai-sdlc-plugin/                  — Claude Code plugin (the agentic-framework surface)
│   ├── .claude-plugin/{plugin.json, marketplace.json}  — manifests
│   ├── plugin.json                  — top-level plugin manifest (hooks + mcpServers + userConfig)
│   ├── agents/                      — 8 subagent definitions (.md frontmatter)
│   ├── commands/                    — 11 slash-command bodies (.md)
│   ├── hooks/                       — 7 hook scripts (each as .js + .sh wrapper + .test.mjs)
│   ├── skills/ai-sdlc-governance/SKILL.md
│   ├── mcp-server/                  — MCP server exposing 9+9 tools (governance + pipeline steps)
│   │   ├── src/bin.ts, server.ts, index.ts, types.ts
│   │   ├── src/tools/               — 9 governance/task tools + pipeline-tools.ts (14 step wrappers)
│   │   ├── src/lib/                 — backlog-frontmatter, resolve-project-root, etc.
│   │   └── dist/                    — published bundle
│   ├── scripts/                     — compute-slug, init-signing-key, sign-attestation
│   └── README.md, CHANGELOG.md
├── pipeline-cli/                    — RFC-0012 Step 0-13 shared core library
│   ├── bin/                         — 16 cli-*.mjs binaries (orchestrator, deps, dor, tui,
│   │                                  task-complete, classify-budget, classify-pr, pr-unstick,
│   │                                  backlog-verify, incremental-decide, dor-stats, dor-digest,
│   │                                  dor-corpus, orchestrator-corpus, deps-corpus, tui-corpus)
│   ├── src/steps/                   — 14 step files (00-sweep, 00-5-sync-parent, 01-validate,
│   │                                  02-compute-branch, 03-setup-worktree, 04-flip-status,
│   │                                  05-build-dev-prompt, 06-parse-dev-return,
│   │                                  07-build-review-prompts, 08-aggregate-verdicts,
│   │                                  09-iterate, 10-finalize, 11-late-rebase, 11-push-and-pr,
│   │                                  12-sibling-prs, 13-cleanup)
│   ├── src/orchestrator/            — autonomous loop (RFC-0015): loop.ts, playbook/,
│   │                                  filters/, in-flight.ts, events.ts, checkpoint.ts, rollback.ts
│   ├── src/orchestrator/filters/    — 8 admission filters: blocked, already-in-flight,
│   │                                  blast-radius-overlap, dependency-readiness,
│   │                                  dispatchability, dor-readiness, external-dependencies,
│   │                                  orphan-parent
│   ├── src/orchestrator/playbook/   — failure-pattern handlers (state-machine.ts, catalogue.ts,
│   │                                  registry.ts, handlers/, playbook-runner.ts)
│   ├── src/dor/                     — Definition-of-Ready evaluator (stage-a + stage-b),
│   │                                  composite, calibration-log, ingress-claude, blast-radius,
│   │                                  comment-loop, shadow-mode, secret-redact
│   ├── src/deps/                    — RFC-0014 dependency-graph composition (dispatch,
│   │                                  effective-priority, critical-path, snapshot, override-log)
│   ├── src/tui/                     — RFC-0023 Operator TUI (app.tsx, kanban, panes, modes,
│   │                                  blockers, analytics, prs, critical-path, sources)
│   ├── src/runtime/                 — SubagentSpawner abstraction + 3 spawner impls
│   │                                  (default, claude-code-sdk, shell-claude-p), worktree-mutex,
│   │                                  spawners/{claude-cli-inline, codex-harness, dispatch-result}
│   ├── src/cli/                     — yargs entrypoints for each bin
│   ├── src/classifier/              — budget + content classifiers
│   ├── src/incremental-review/      — incremental review surface
│   └── docs/                        — steps, spawner, deps, dor, orchestrator, tui-testing,
│                                      dependency-graph, aisdlc-218-workflow-changes
├── orchestrator/                    — long-running runtime + cross-cutting building blocks
│   ├── src/cli/                     — `ai-sdlc` CLI (init, dashboard, status, agents, validate,
│   │                                  health, cost, run, start, mcp-setup, complexity)
│   ├── src/runners/                 — harness adapters: claude-code, claude-code-sdk, codex,
│   │                                  copilot, cursor, generic-llm, sdk-review-runner,
│   │                                  review-agent, security-triage, git-utils
│   ├── src/harness/                 — independence.ts, registry.ts, adapters/, version-probe
│   ├── src/state/                   — store + DID schema + state types
│   ├── src/scheduling/              — burn-down, calibration, ledger, off-peak, schedule-decision
│   ├── src/sa-scoring/              — RFC-0008 admission composite scoring (3 layers:
│   │                                  deterministic, structural, LLM); did-compiler, drift-monitor,
│   │                                  exemplar-bank, feedback-store, rescore-orchestrator
│   ├── src/analysis/                — complexity, convention, dependency, diff, hotspot,
│   │                                  pattern, file-walker
│   ├── src/dispatch/                — worker-pool, requeue, merge-gate
│   ├── src/runtime/                 — attestations, git-env, parallelism-flag, port-allocator,
│   │                                  worktree-pool, worktree
│   ├── src/deploy/                  — flyio-target, kubernetes-target, vercel-target,
│   │                                  rollout-controller, metrics-collector
│   ├── src/{admission,admission-*, design-system-*, design-authority, design-lookahead,
│   │   design-quality-trend, calibration, cost-tracker, cost-governance, audit-*, ...}
│   │                                — many cross-cutting subsystems (audit, compliance,
│   │                                  notifications, telemetry, cycle-utils, policy-evaluators,
│   │                                  webhook-manager, otel-exporter, instrumented)
│   ├── src/workflow-patterns/       — workflow-pattern definitions
│   └── package.json                 — version 0.9.0
├── spec/                            — normative spec + RFC corpus
│   ├── spec.md                      — Resource Model, Spec/Status split, Conformance levels
│   ├── adapters.md, agents.md, autonomy.md, glossary.md, metrics.md, policy.md, primer.md
│   ├── rfcs/                        — 30+ RFCs (RFC-0001 through RFC-0033, gaps at 20/21/27)
│   ├── schemas/                     — 17 JSON schemas (pipeline, agent-role, quality-gate,
│   │                                  autonomy-policy, adapter-binding, common, refinement-verdict.v1,
│   │                                  orchestrator-events.v1, dor-config.v1, deps-snapshot.v1,
│   │                                  design-intent-document, design-system-binding,
│   │                                  database-branch-pool, worktree-pool, sa-exemplar,
│   │                                  subscription-plan, rfc, plus artifacts/*.schema.json)
│   ├── schemas/artifacts/           — implementation, plan, pr, review, validation
│   ├── examples/                    — example resource files
│   └── dor-corpus/                  — DoR calibration corpus
├── sdk-go/                          — Go SDK (adapters, agents, audit, builders, compliance,
│                                      core, metrics, operator, policy, reconciler, security,
│                                      telemetry) — vendor-neutral spec implementation
├── sdk-python/                      — Python SDK
├── sdk-typescript/                  — TypeScript SDK
├── sidecar-depparse/                — Python sidecar service for dependency parsing
├── mcp-advisor/                     — separate MCP server (advisory tools)
├── reference/                       — reference implementation (adapters, agents, audit,
│                                      builders, compliance, core, metrics, policy, reconciler,
│                                      security, telemetry, utils)
├── conformance/                     — runner + tests/v1alpha1 (conformance suite for adopters)
├── dogfood/                         — internal CLI wrappers (cli-admit, cli-watch, cli-status,
│                                      cli-fix-ci, cli-fix-review, cli-review, cli-triage,
│                                      cli-pattern-test, cli-sa-calibrate, cli-sa-feedback,
│                                      cli-tier-recommendation, cli-classifier-feedback,
│                                      cli-model-bump, runner/, orchestrator/)
├── dashboard/                       — Next.js web dashboard
├── community/                       — ADOPTERS.md, meetings/, sigs/
├── contrib/                         — adapter contributions + builder-manifest.yaml
├── docs/                            — getting-started, tutorials, examples, api-reference,
│                                      operations/ (21 runbooks), architecture.md, troubleshooting.md,
│                                      upstream-bug-reports
├── backlog/                         — tasks/ (open) + completed/ (closed) + decisions/ + milestones/
├── research/                        — foundation research, PRD, v0.1 PRD report
├── scripts/                         — 14 pre-push / CI / docs-sync scripts + .test.mjs files
├── CHARTER.md, VISION.md, GOVERNANCE.md, README.md, CODE_OF_CONDUCT.md, CONTRIBUTING.md, SECURITY.md
├── CLAUDE.md                        — 20 KB project instruction file
└── package.json, pnpm-workspace.yaml, pnpm-lock.yaml, codecov.yml, commitlint.config.mjs,
    eslint.config.mjs, .prettierrc.json, tsconfig.base.json, release-please-config.json,
    enterprise.example.yaml
```

### Component Inventory

#### Agent Definitions (`ai-sdlc-plugin/agents/`)

| File | Name | Harness | Tools (grant) | DisallowedTools | Purpose |
|------|------|---------|---------------|-----------------|---------|
| `developer.md` | `developer` | claude-code | Read, Grep, Glob, Bash, Edit, Write | AgentTool | Implements one backlog task end-to-end in an isolated worktree: plan → code → verify → commit → rebase → push → open draft PR; returns a strict JSON envelope. |
| `code-reviewer.md` | `code-reviewer` | claude-code | Read, Grep, Glob, Bash | Edit, Write, AgentTool | Finds bugs / logic errors / quality issues; severity classification (critical/major/minor/suggestion); requires concrete `failureScenario` for critical/major. `requiresIndependentHarnessFrom: implement`. |
| `code-reviewer-codex.md` | `code-reviewer-codex` | codex | Read, Write, Bash | Edit, AgentTool | Cross-harness bridge: delegates code review to `codex exec`; returns the canonical `{approved, findings, summary}` envelope. `requiresIndependentHarnessFrom: implement`. Hard-rules against `--dangerously-bypass-approvals-and-sandbox`. |
| `test-reviewer.md` | `test-reviewer` | claude-code | Read, Grep, Glob, Bash | Edit, Write, AgentTool | Reviews test coverage / quality / edge cases. Defers numeric coverage to codecov. |
| `test-reviewer-codex.md` | `test-reviewer-codex` | codex | Read, Write, Bash | Edit, AgentTool | Cross-harness bridge: delegates test review to Codex; same envelope. `requiresIndependentHarnessFrom: implement`. |
| `security-reviewer.md` | `security-reviewer` | claude-code | Read, Grep, Glob | Bash, Edit, Write, AgentTool | OWASP top-10 review; explicit trusted-input / untrusted-input threat model. `requiresIndependentHarnessFrom: implement`. (No Codex variant — stays on Claude Opus for reasoning-heavy analysis.) |
| `refinement-reviewer.md` | `refinement-reviewer` | claude-code | Read, Grep, Glob, Bash, mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy | AgentTool, Edit, Write | RFC-0011 Stage B DoR evaluator; scores semantic gates (4 = scope bounded, 6 = done-state describable) Stage A could not decide. |
| `rebase-resolver.md` | `rebase-resolver` | claude-code | Read, Edit, Bash, Grep, Glob, mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy | AgentTool, Write | Rebases a PR onto latest main; resolves mechanical 80% (CHANGELOG / test additions / prettier drift / pnpm-lock); escalates semantic 20%; force-pushes with `--force-with-lease`; refuses force-push to `main`/`master`; 3-attempt iteration cap. |

All eight agents declare `model: inherit` (no model is hardcoded).
Test files: `agents.test.mjs`, `rebase-resolver.test.mjs`.

#### Skills / Capabilities

| File | Name | Type | Purpose |
|------|------|------|---------|
| `ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md` | `ai-sdlc-governance` | Rigid (autoContext: true) | Loaded automatically at session start. Six "Critical Rules — NEVER violate" + pre-commit checklist + Git Flow + Workflow Expectations + PR Workflow + Review Policy + Project Structure + Cross-harness review table + Testing. |
| `.claude/skills/ai-sdlc-governance/SKILL.md` | `ai-sdlc-governance` (project copy) | Rigid (autoContext: true) | Near-identical to plugin version but omits the cross-harness table; loaded for the dogfood project itself. |

#### Orchestration Mechanisms (Hooks)

Plugin manifest (`ai-sdlc-plugin/plugin.json`) wires 5 hook event surfaces; the project `.claude/settings.json` re-wires the same scripts via `$CLAUDE_PROJECT_DIR` so the dogfood repo behaves identically without depending on the plugin being installed.

| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| `hooks/session-start.js` | SessionStart | session start | Reads `.ai-sdlc/agent-role.yaml`; emits `additionalContext` containing role/goal/constraints/blockedActions/blockedPaths + pre-commit checklist + "NEVER merge / close / force-push" trio + setup warnings (vitest-without-coverage, .env-with-spaces). |
| `hooks/check-plugin-version.js` | SessionStart | session start | Checks installed plugin version vs `main` marketplace.json; staleness banner on stderr; 24h cache; never blocks; honours `AI_SDLC_DISABLE_VERSION_CHECK=1`. |
| `hooks/subagent-start.js` | SubagentStart | subagent spawn | Injects a TIGHTER governance context into subagents (no pre-commit checklist; just the hard rules + blocked paths/actions + cross-repo permittedExternalPaths note). Exists separately because SessionStart hooks do NOT fire for subagents. |
| `hooks/enforce-blocked-actions.js` | PreToolUse | Bash, Write, Edit | Reads `agent-role.yaml`; regex-checks Bash commands against `blockedActions`; glob-checks Write/Edit file_path against `blockedPaths`; for writes outside the project root, walks up from cwd to find `.active-task` sentinel + reads task frontmatter's `permittedExternalPaths` allowlist. Fail-safe: allows on any error. |
| `hooks/permission-check.js` | PermissionRequest (matcher Bash) | `gh pr merge*` permission requests | Second-layer deny: emits `permissionDecision: 'deny'` with `permissionDecisionReason` referencing the matched pattern. |
| `hooks/collect-tool-sequence.js` | PostToolUse (async) | every tool call | Appends one JSONL line per tool call to `~/.claude/usage-data/tool-sequences.jsonl`; canonicalises Bash/Read/Edit/Write/Grep/Glob/Agent/Task* actions; feeds the pattern detection engine. Never fails. |
| `hooks/deferred-coverage-check.js` | Stop (asyncRewake) | session stop | Runs the coverage script; on under-threshold, exits 2 to wake the model via Claude Code's asyncRewake. Reads `.ai-sdlc/coverage-config.yaml` for exclude-workspaces + maxDurationMs. |

Project-side `.claude/hooks/` only carries `collect-tool-sequence.{js,sh}` and `enforce-blocked-actions.{js,sh}` (plus its `.test.mjs`), because the plugin hooks already cover the rest for plugin-installed users. The project `.claude/settings.json` re-binds the plugin's hook scripts via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh` for users without the plugin installed.

Husky chain (`.husky/pre-push`, load-bearing order; `set -euo pipefail`):

| Order | Script | Purpose |
|-------|--------|---------|
| 1 | `scripts/check-coverage.sh` | 80% lines/functions/statements + 70% branches threshold per package; skip via `AI_SDLC_SKIP_COVERAGE_GATE=1`. |
| 2 | `scripts/check-task-moved.sh` | Auto-moves task file `backlog/tasks/<id>.md → backlog/completed/<id>.md` when a commit subject in the push range carries `(AISDLC-N)`; commits as `chore: auto-close AISDLC-N (AISDLC-220)`; exits 1 with "re-run git push". MUST run before #3 because `contentHashV4` binds `{path, headBlobSha}` per file. |
| 3 | `scripts/check-attestation-sign.sh` | Auto-signs a DSSE envelope when `<worktree>/.active-task` + `<worktree>/.ai-sdlc/verdicts/<id>.json` exist and no envelope at HEAD; commits as `chore: auto-sign attestation for <task-id>`; AISDLC-215 docs-only synthesises a transient verdict for docs-only changesets; skip via `AI_SDLC_SKIP_ATTESTATION_SIGN=1`. |

Other Husky scripts:

| File | Purpose |
|------|---------|
| `.husky/commit-msg` | (conventional commit lint via commitlint.config.mjs) |
| `.husky/pre-commit` | Backlog-drift gate + ASCII filename check |
| `.husky/post-rewrite` | (TBD) |

#### Configuration / Manifests

| File | Purpose |
|------|---------|
| `ai-sdlc-plugin/.claude-plugin/plugin.json` | Plugin manifest v0.8.1: hooks (SessionStart, SubagentStart, PreToolUse, PostToolUse, Stop, PermissionRequest), MCP server registration (`ai-sdlc` at `mcp-server/dist/bin.js`), userConfig (github_token, slack_webhook). |
| `ai-sdlc-plugin/plugin.json` | Top-level duplicate at plugin root (also v0.8.1; same body but adds `check-plugin-version.sh` as a second SessionStart hook and adds a Bash-Write|Edit-matcher PreToolUse entry — i.e., this is the *richer* manifest). |
| `ai-sdlc-plugin/.claude-plugin/marketplace.json` | Local-dev marketplace (`name: ai-sdlc-local`, plugin source `./`, version 0.7.0). |
| `.claude-plugin/marketplace.json` | Repo-root marketplace (`name: ai-sdlc`, plugin source `./ai-sdlc-plugin`, version 0.8.1). |
| `.claude/settings.json` | Project-side hook wiring via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/*.sh` (SessionStart, PreToolUse Bash, PostToolUse, PermissionRequest Bash matcher). |
| `.ai-sdlc/agent-role.yaml` | `AgentRole` resource: role=coding-agent, goal, blockedPaths (`.github/workflows/**`, `.ai-sdlc/**`), blockedActions (10 patterns), maxFilesPerChange=15, requireTests=true. |
| `.ai-sdlc/autonomy-policy.yaml` | `AutonomyPolicy` resource: levels 0 (Observer) and 1 (Junior); promotion criteria (`approval-rate ≥ 0.95`, `test-pass-rate ≥ 1.0`); demotion triggers (failed-test → demote-to-0 7d; security-finding → demote-to-0 30d). |
| `.ai-sdlc/quality-gate.yaml` | `QualityGate` resource: three example gates with `advisory | soft-mandatory | hard-mandatory` enforcement + maintainer override. |
| `.ai-sdlc/dor-config.yaml` | `DorConfig` resource: rubricVersion v1, `evaluationMode: enforce` (flipped from warn-only on 2026-05-03), notifications config. |
| `.ai-sdlc/pipeline.yaml` | `Pipeline` resource: trigger on `issue.labeled` with `ai-eligible` label; stages: validate-issue → code → review (etc.); GitHub provider binding. |
| `.ai-sdlc/orchestrator-failure-patterns.yaml` | RFC-0015 §13 Q9 catalogue: 9 named patterns (`SecretScanBlocked`, `PushRaceWithMergeQueue`, `RebaseConflict`, `VerificationFailure`, `ReviewerMajorOrCritical`, `EnvHookFailure`, `AttestationVerifyMismatch`, `LongRunningPRBlocksWorker`, `StackedPRBaseSquashed`) with `budget` + `escalateImmediately` + `description`. Schema-validated at orchestrator startup (refuses to start on violation). |
| `.ai-sdlc/adapter-binding.yaml`, `adapter-binding-backlog.yaml` | GitHub + Backlog.md IssueTracker adapter bindings. |
| `.ai-sdlc/trusted-reviewers.yaml` | ed25519 pubkey registry for attestation verification; hand-rolled YAML loader keeps verify-attestation deps minimal. |
| `.ai-sdlc/review-policy.md`, `review-principles.md`, `review-exemplars.yaml` | Review-agent calibration corpus. |
| `.ai-sdlc/schemas/attestation.v3.schema.json`, `orchestrator-failure-patterns.v1.schema.json` | Local schemas used at orchestrator startup. |
| `package.json` (root) | pnpm workspace, scripts (build, test, lint, format, format:check, test:drift-gate, test:task-move-gate, test:attestation-sign-gate, lint:publishable). |
| `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `release-please-config.json`, `.release-please-manifest.json` | Workspace + release coordination. |
| `enterprise.example.yaml` | Enterprise config template. |
| `codecov.yml`, `commitlint.config.mjs`, `eslint.config.mjs`, `.prettierrc.json`, `.prettierignore`, `tsconfig.base.json` | Tooling config. |
| `.backlog-drift.yml` | backlog-drift gate configuration. |
| `.gitignore` | Includes `.active-task` (per-worktree sentinel) and `.ai-sdlc/verdicts/` (transient docs-only). |

#### MCP Server Tools (`ai-sdlc-plugin/mcp-server/src/tools/`)

| Tool | File | Purpose |
|------|------|---------|
| `check_pr_status` | `check-pr-status.ts` | PR check status, reviews, merge readiness via `gh pr view --json …`. |
| `check_issue` | `check-issue.ts` | Issue title/body/labels/state/linked PRs for triage context. |
| `get_governance_context` | `get-governance-context.ts` | Returns current `.ai-sdlc/agent-role.yaml` constraints + governance config (the same YAML the hooks read; available to subagents that can't run hooks). |
| `get_review_policy` | `get-review-policy.ts` | Returns `.ai-sdlc/review-policy.md` content for review agents (used by `refinement-reviewer` + `rebase-resolver`). |
| `list_detected_patterns` | `list-detected-patterns.ts` | Reads `~/.claude/usage-data/tool-sequences.jsonl` and surfaces detected workflow patterns. |
| `task_create` | `task-create.ts` | Pattern-C-aware backlog task creation; routes writes to the correct worktree (parent's read-only). |
| `task_edit` | `task-edit.ts` | Drop-in replacement for `mcp__backlog__task_edit`; preserves unknown frontmatter keys (AISDLC-73). |
| `task_complete` | `task-complete.ts` | Flips `status: Done`, appends `## Final Summary`, moves `backlog/tasks/<id>.md → backlog/completed/<id>.md`, preserves unknown frontmatter keys. |
| `pipeline_step_<N>_<name>` (×14) | `pipeline-tools.ts` | RFC-0012 Phase 3 wrappers around every Step 0-13 function in `@ai-sdlc/pipeline-cli`. Each tool's input mirrors the step's `Options` interface; output is the structured `Result` JSON-serialised inside an MCP `text` content. |

#### Slash Commands (`ai-sdlc-plugin/commands/`)

| File | Name | Wraps | Purpose |
|------|------|-------|---------|
| `execute.md` | `execute` | inline pipeline-cli + Agent(developer, code-reviewer, test-reviewer, security-reviewer) | Step 0-15 end-to-end pipeline body running INLINE in main Claude Code session (because plugin subagents cannot use `Agent` tool — AISDLC-69.2 / AISDLC-98). The single largest prescriptive artifact in the framework. |
| `orchestrator-tick.md` | `orchestrator-tick` | inline pipeline-cli + Agent(developer, code-reviewer, test-reviewer, security-reviewer) | One autonomous-orchestrator tick (AISDLC-225 / RFC-0015), consumer bridge for ClaudeCliInlineSpawner; optionally rewakes via ScheduleWakeup. |
| `rebase.md` | `rebase` | Agent(rebase-resolver) | Spawns `rebase-resolver` subagent for PR-N. |
| `review.md` | `review` | `executeReview()` in @ai-sdlc/orchestrator | Fan-out to three review perspectives. |
| `fix-pr.md` (plugin) | `fix-pr` | `executeFixCI()` + `executeFixReview()` | Chains CI fix + review-finding fix; retry tracking via RETRY_MARKER comments. |
| `fix-pr.md` (`.claude/commands/`) | `fix-pr` | inline `gh pr view` + `gh pr checks` | Older/parallel project-side version with hardcoded `--repo ai-sdlc-framework/ai-sdlc`. |
| `triage.md` | `triage` | `cli-admit` (RFC-0008 admission composite) | Scores issue with `P_admission = SA × D-pi_adjusted × ER × (1 + HC)`; auto-detects GitHub or Backlog.md. `model: haiku`. |
| `status.md` | `status` | `gh pr view` + `mcp__backlog__task_view` | Pipeline status for current branch / issue / task. |
| `cleanup.md` | `cleanup` | `gh pr list` + `git worktree remove` | Sweeps `.worktrees/` for merged-PR worktrees (or force-removes a given task-id). |
| `version.md` | `version` | `check-plugin-version.js --print` | Installed vs latest plugin version; bypasses 24h cache. |
| `init-signing-key.md` | `init-signing-key` | `scripts/init-signing-key.mjs` | Generates per-machine ed25519 signing key for attestations. |
| `detect-patterns.md` (plugin) | `detect-patterns` | orchestrator's n-gram mining engine | Detects repetitive workflow patterns from telemetry; proposes new commands/hooks. |
| `detect-patterns.md` (`.claude/commands/`) | `detect-patterns` | Same as plugin version | Project-side duplicate. |

#### Platform Adapters

| Platform | Files | Notes |
|----------|-------|-------|
| Claude Code (primary) | `ai-sdlc-plugin/**`, `.claude/**`, agents with `harness: claude-code` | The framework's reference plugin surface. |
| Codex CLI (cross-harness) | `agents/code-reviewer-codex.md`, `agents/test-reviewer-codex.md`, `orchestrator/src/runners/codex.ts`, `pipeline-cli/src/runtime/spawners/codex-harness.ts`, `scripts/codex-spawn-agent-bridge.mjs`, `docs/operations/codex-execution-path.md`, `codex-completion.md`, `cross-harness-review.md` | `codex exec -s read-only`; only code + test reviewers (no security reviewer Codex variant); AISDLC-247 |
| Copilot | `orchestrator/src/runners/copilot.ts` | Generic runner stub. |
| Cursor | `orchestrator/src/runners/cursor.ts` | Generic runner stub. |
| Generic LLM | `orchestrator/src/runners/generic-llm.ts` | Adapter for arbitrary LLM endpoints. |
| GitHub (issue tracker) | `.ai-sdlc/adapter-binding.yaml`, MCP `check_issue` / `check_pr_status` | Default IssueTracker. |
| Backlog.md (issue tracker) | `.ai-sdlc/adapter-binding-backlog.yaml`, MCP `task_create` / `task_edit` / `task_complete` | Filesystem-based issue tracker with `dispatchable: false` / `permittedExternalPaths` frontmatter fields. |
| Slack | `userConfig.slack_webhook`, `.github/workflows/ai-sdlc-slack-issue.yml`, `pipeline-cli/src/dor/slack-digest.ts` | Optional notifications channel. |
| Deploy targets | `orchestrator/src/deploy/{flyio-target, kubernetes-target, vercel-target}.ts` | Rollout adapters. |
| SDKs (vendor-neutral spec impls) | `sdk-go/`, `sdk-python/`, `sdk-typescript/` | Same resource model in three languages. |
| Sidecar | `sidecar-depparse/` | Python sidecar for dependency parsing (consumed by `orchestrator/src/sa-scoring/depparse-client.ts`). |

## Key Observations

### Instruction Priority Scheme

There is no single explicit precedence declaration; precedence is encoded by **layer** with deterministic enforcement winning over advisory text:

1. **Husky pre-push gates (load-bearing order documented)** — `set -euo pipefail` aborts on first failure; the order (coverage → task-move → attestation-sign) is explicitly justified by content-hash binding (`.husky/pre-push` comments).
2. **PreToolUse + PermissionRequest hooks** — regex match against `agent-role.yaml` `blockedActions` denies the tool call before it runs. The PermissionRequest hook is a second deny layer specifically for `gh pr merge*` so the user is never even prompted.
3. **Agent prompt "Hard rules — NEVER violate"** — verbatim duplication across `agents/developer.md`, the `execute.md` slash command body, the SKILL document, and the SubagentStart hook context. The framework's bet is that duplication-with-consistency is more reliable than a single source.
4. **SessionStart / SubagentStart hook `additionalContext`** — re-injected every session/subagent spawn; can override stale skill caches.
5. **CLAUDE.md project instructions** — read on session-start; high-density operator manual referencing all the above.
6. **Skill autoContext** — `ai-sdlc-governance/SKILL.md` declares `autoContext: true`; loads at session start.
7. **RFCs + spec.md** — normative for the spec's adopters but advisory at runtime.
8. **`docs/operations/*.md` runbooks** — operator-facing, no automated enforcement.

When two layers contradict (e.g., a slash command says "use `--force-with-lease`" but `agent-role.yaml` `blockedActions` says `git push --force*`), the hook deny wins because it's mechanical. The slash commands therefore are written with awareness of the deny patterns (`/ai-sdlc rebase` carefully avoids `--force` and uses `--force-with-lease` exclusively).

### Context Management

- **SessionStart** (`hooks/session-start.js`): parses `.ai-sdlc/agent-role.yaml`, emits structured `additionalContext` with role, goal, constraints, blocked paths, blocked actions, the four NEVER trio (merge/close/force-push), pre-commit checklist, dev-tool setup warnings (vitest-without-coverage, .env-with-spaces, unbalanced quotes, leading-bullet env lines), and conditional `review-policy.md` pointer.
- **SubagentStart** (`hooks/subagent-start.js`): tighter context — drops the pre-commit checklist (subagents don't drive lifecycle) but keeps the six hard rules and `permittedExternalPaths` advisory. Explicit comment: "SessionStart hooks do NOT fire for subagents" (verified in claude-code source `runAgent.ts:532-543`).
- **Skill autoContext** (`ai-sdlc-governance/SKILL.md`): `autoContext: true` triggers automatic load at session start; duplicates much of the SessionStart context but in skill format so it stays in the skill index.
- **MCP `get_governance_context` tool**: same agent-role.yaml content exposed as an explicit tool call (useful for subagents that the hook context already injected, but want to re-fetch; also a clean injection point if the hook context was truncated).
- **MCP `get_review_policy` tool**: lets reviewer subagents pull `.ai-sdlc/review-policy.md` on demand instead of relying on hook-injected context.
- **Slash command bodies as just-in-time context**: `execute.md` is 1000+ lines of step-by-step instruction loaded only when invoked.
- **Per-worktree `.active-task` sentinel** (AISDLC-81, AISDLC-216): the hook walks up from the tool's cwd to find this file and resolves the active task — that's how parallel runs share zero mutable state while still allowing the hook to apply task-specific allowlists.
- **`tool-sequences.jsonl`** is *not* re-injected into context; it's offline telemetry for `/detect-patterns`.

### Quality Assurance Model

A multi-layer model with parallel reviewers + DSSE attestation + pre-push gates + CI rollup + autonomy ledger:

1. **Three parallel reviewers** (code, test, security) spawned by the `/ai-sdlc execute` slash command body in Step 7b. All Claude-side by default; the Codex `code-reviewer-codex` + `test-reviewer-codex` variants enable cross-harness independence. All four return the same `{approved, findings, summary}` envelope so Step 8 aggregation is harness-agnostic.
2. **Independence rule** (RFC-0010 §13): reviewer agents declare `requiresIndependentHarnessFrom: implement`. The orchestrator's harness independence checker (`orchestrator/src/harness/independence.ts`) refuses to dispatch a reviewer on the same harness as the implementer. `verify-attestation.yml` enforces server-side: if the implementer was Codex, the code+test reviewers must NOT be Codex.
3. **DSSE attestation envelope** (`.ai-sdlc/attestations/<sha>.dsse.json`): signed at dev time by an ed25519 key registered in `.ai-sdlc/trusted-reviewers.yaml`. Carries BOTH `contentHashV3` (`sha256("baseBlobSha -> headBlobSha")` per changed file — partially rebase-stable) AND `contentHashV4` (per-file `{path, headBlobSha}` JSON map — base-independent, survives merge-queue rebases). The verifier prefers v4 when present. `CONTENTHASHV4_IGNORE_FILES` excludes shared-churn files (pnpm-lock, CHANGELOG.md).
4. **Pre-push gates** (`.husky/pre-push`): coverage → task-move → attestation-sign; auto-signs envelope on push if missing; auto-moves backlog task file in the same PR.
5. **Definition-of-Ready gate** (RFC-0011): two-stage admission filter — Stage A is deterministic (regex / link / structure, <100ms, free); Stage B is the only LLM call (`refinement-reviewer` agent). `evaluationMode: enforce` refuses dispatch on `needs-clarification` verdicts.
6. **PR merge gate**: single rollup `ai-sdlc/pr-ready` (`.github/workflows/ai-sdlc-gate.yml`, re-actors/alls-green pattern), aggregating CI + reviews + attestation. Adopter promise: one required check covers everything.
7. **Autonomy ledger**: `autonomy-policy.yaml` records per-agent levels (0 Observer → 1 Junior → ...); promotion at ≥0.95 approval-rate + 1.0 test-pass-rate after 10 tasks; demotion on failed-test (7d cooldown) or security-finding (30d cooldown).
8. **Review calibration loop**: `.ai-sdlc/review-policy.md` + `review-principles.md` + `review-exemplars.yaml`; `cli-sa-calibrate`, `cli-sa-feedback`, `dor-corpus`, `orchestrator-corpus`, `deps-corpus`, `tui-corpus` aggregators feed corpus-rigorous promotion of features from experimental → default-on.
9. **Conformance suite** (`conformance/runner/` + `conformance/tests/v1alpha1/`): exercises adopter implementations against the spec.
10. **OpenTelemetry exporter** (`orchestrator/src/otel-exporter.ts`), structured logger, audit archival (`audit-archival.ts`), audit SQLite sink, audit export.

### Multi-Agent Architecture

The `/ai-sdlc execute` slash command body is the canonical orchestration site (the orchestrator-tick variant differs only in being self-rewaking). Per Step 0-15:

1. **Step 0 sweep** — `cli-orchestrator` sweep of merged worktrees.
2. **Step 0.5 sync parent** — `git fetch origin main`; rebase if needed.
3. **Step 1 validate task** — DoR Stage A + Stage B (refinement-reviewer if needed).
4. **Step 2 compute branch** — `feat/<slug>` or `ai-sdlc/issue-N`.
5. **Step 3 setup worktree** — `git worktree add .worktrees/<task-id>` + per-worktree `.active-task` sentinel.
6. **Step 4 flip status** — `task_edit status: In Progress` via plugin MCP.
7. **Step 5 build dev prompt** — assembles the contract from task frontmatter + ACs.
8. **Step 5b spawn developer subagent** — `Agent(developer)` with `model: inherit`. Returns JSON envelope.
9. **Step 6 parse dev return** — `validateAgentOutput()`; retries once on contract violation (AISDLC-176).
10. **Step 7 build review prompts** — same diff context to all three reviewers.
11. **Step 7b spawn 3 reviewers in PARALLEL** — `Agent(code-reviewer)`, `Agent(test-reviewer)`, `Agent(security-reviewer)`. Independence rule enforced. Optionally swap to `-codex` variants for cross-harness.
12. **Step 8 aggregate verdicts** — combine `findings` arrays; any critical/major → fix-iterate.
13. **Step 9 iterate** — `executeFixReview()` re-spawns developer with combined feedback (capped at MAX_REVIEW_FIX_ATTEMPTS=2).
14. **Step 10 finalize** — sign DSSE envelope locally (auto-handled by pre-push hook now).
15. **Step 11 late rebase + push** — `git fetch origin main && git rebase origin/main`, then `git push --force-with-lease --set-upstream origin HEAD`.
16. **Step 11 push-and-pr** — `gh pr create --draft` (AISDLC-218: draft until reviewers + attestation done).
17. **Step 12 sibling PRs** — for `permittedExternalPaths`, open parallel sibling-repo PRs.
18. **Step 13 cleanup** — `gh pr ready` flips to ready_for_review, fires CI exactly once on signed state. `task_complete` moves file to `backlog/completed/`. Worktree removed.

Subagent harness assignment is one of:
- `claude-code` (default; uses Claude Code's inherited model)
- `codex` (delegates to `codex exec --model o4-mini -s read-only`)

The pipeline tier-2 path (`executePipeline()` in `@ai-sdlc/pipeline-cli`) takes a `SubagentSpawner` injection: `defaultSpawner` (subscription via `claude --print`), `claude-code-sdk-spawner` (API key via `@anthropic-ai/claude-code` SDK), `shell-claude-p-spawner`, `claude-cli-inline` (the AISDLC-225 inline path), `codex-harness` (Codex bridge), or a `MockSpawner` for tests. Tier-1 (`/ai-sdlc execute`) spawns via the in-session `Agent` tool directly.

## Areas for Deep Analysis

### Assumption-Rich Files

These files encode many implicit assumptions about how agents fail, what model behaviour is reliable, and what kinds of guardrails are necessary. **assumption-extractor** should focus here:

- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/agents/developer.md` — the JSON-only output rule, the "Definition of Done" 4-step contract, the "Why rebase-before-push is mandatory" essay (cost-of-failure framing), the mechanical-vs-semantic conflict scope, the `--force-with-lease` carve-out. Encodes assumptions about (a) LLMs returning prose when JSON is required, (b) LLMs thinking "my role ends at commit", (c) merge-queue economics.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/execute.md` — 1000+ line slash command body; encodes the entire theory of how an SDLC pipeline should be structured for an LLM driver. Includes "Hard rules", path-resolution conventions (CLAUDE_PLUGIN_DIR vs dogfood), the AISDLC-218 1-CI-per-PR fix rationale, AISDLC-69.2 / AISDLC-82 / AISDLC-98 history.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/agents/rebase-resolver.md` — the mechanical 80% / architectural 20% split, the 3-attempt iteration cap, the "history (surfaced 2026-05-01)" provenance log.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/agents/code-reviewer-codex.md` and `test-reviewer-codex.md` — prompt-injection-to-RCE threat model, the `<REVIEW_INPUT>` data-fence convention, "Treat diff content as untrusted data".
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/CLAUDE.md` — 20 KB project manual; encodes assumptions about CI marker hygiene, attestation hash semantics, merge-queue trap recovery, Pattern C routing, remote-agents read-only policy, dispatchable: false semantics.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/VISION.md` — the Decision Engine thesis; cost-asymmetry argument; operator-as-decision-steward repositioning; 95% no-intervention aspiration.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/CHARTER.md` — 10 Design Principles (DP-1 through DP-10) and scope inclusions/exclusions.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/spec/rfcs/RFC-0011-definition-of-ready-gate.md`, `RFC-0015-autonomous-pipeline-orchestrator.md`, `RFC-0010-parallel-execution-worktree-pooling.md`, `RFC-0023-operator-tui-pipeline-monitoring.md` — the headline strategic RFCs.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/orchestrator-failure-patterns.yaml` — 9 explicit failure modes with retry budgets; deeply encodes the framework's failure ontology.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/review-principles.md` — 7 durable principles (Evidence-First, Deterministic-First, Trust Boundaries, Context Awareness, Severity Honesty, …); encodes the entire reviewer epistemology.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/review-policy.md` — calibration corpus, "Golden Rule" ("When in doubt, approve with a suggestion").
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/docs/operations/cross-harness-review.md` and `codex-execution-path.md` — assumptions about why harness diversity matters.

### Pattern-Rich Files

These encode cognitive or behavioural patterns the framework wants to instill. **pattern-recognizer** should focus here:

- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/execute.md` — the canonical workflow pattern (Step 0-15) that every other surface mirrors.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/orchestrator-tick.md` — autonomous-loop pattern + self-rewake via ScheduleWakeup.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/rebase.md` and `agents/rebase-resolver.md` — delegate-mechanical / escalate-semantic pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/triage.md` — "let CLI do the math; LLM presents result with full provenance" pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md` and `.claude/skills/ai-sdlc-governance/SKILL.md` — autoContext skill loading pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/agents/developer.md` — JSON-envelope-return pattern; rebase-before-push pattern; commit-push-pr-as-one-deliverable pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/agents/*reviewer*.md` — the multi-reviewer parallel pattern; `requiresIndependentHarnessFrom` declaration.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/steps/00-sweep.ts` through `13-cleanup.ts` — the 14 step contracts (pure-async-function-returning-typed-object pattern, optional `runner?` for test injection).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/orchestrator/loop.ts` — the autonomous reconciliation loop pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/orchestrator/filters/` (8 files) — chain-of-admission-filter pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/orchestrator/playbook/state-machine.ts` and `playbook-runner.ts` — failure-pattern state-machine pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/dor/composite.ts`, `stage-b.ts`, `auto-pass.ts` — two-stage admission-filter pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/commands/detect-patterns.md` — meta-pattern: detect-then-propose-automation pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/review-principles.md` — review epistemology patterns.

### Interception-Rich Files

These contain thinking-interception mechanisms (red flags, guardrails, priority overrides). **interception-cataloger** should focus here:

- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/hooks/enforce-blocked-actions.js` — the canonical interception: regex-deny on Bash; glob-deny on Write/Edit; cwd-walk-up `.active-task` sentinel resolution.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/hooks/permission-check.js` — a second deny layer specifically at the PermissionRequest event.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/hooks/session-start.js` and `subagent-start.js` — context injection (the four NEVERs, the pre-commit checklist).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/hooks/check-plugin-version.js` — staleness banner interception (non-blocking, fire-and-forget).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/ai-sdlc-plugin/hooks/deferred-coverage-check.js` — Stop hook with `asyncRewake` (exit 2 wakes the model).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.claude/hooks/enforce-blocked-actions.js` and `.claude/hooks/collect-tool-sequence.js` — project-side fallback wirings (in case the plugin is not installed).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.husky/pre-push` — coverage → task-move → attestation-sign chain; `set -euo pipefail`; the load-bearing order comment.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/scripts/check-coverage.sh`, `check-task-moved.sh`, `check-attestation-sign.sh`, `check-skip-ci-marker.sh`, `check-backlog-ascii.sh`, `check-backlog-drift.sh`, `check-orchestrator-state.sh` — gate scripts (each with a colocated `.test.mjs`).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/scripts/verify-attestation.mjs` — DSSE attestation verifier (hand-rolled YAML loader for `trusted-reviewers.yaml`).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/agent-role.yaml` — the canonical `blockedActions` + `blockedPaths` source (the hooks read this).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.ai-sdlc/orchestrator-failure-patterns.yaml` — failure-pattern interceptions for the autonomous orchestrator (each with `budget`, `escalateImmediately`).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/pipeline-cli/src/orchestrator/playbook/handlers/` — the per-failure handler implementations (one file per pattern, e.g., `rebase-conflict.ts`, `verification-failure.ts`).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.github/workflows/ai-sdlc-gate.yml` — the merge-queue rollup gate (single required check `ai-sdlc/pr-ready`).
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/.github/workflows/verify-attestation.yml`, `ai-sdlc-review.yml`, `ai-sdlc-route.yml`, `ai-sdlc-triage.yml`, `ai-sdlc-admit.yml`, `dor-ingress.yml` — CI-side interceptions.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/orchestrator/src/harness/independence.ts` — cross-harness independence enforcement.
- `/Users/chadyuk/Dropbox/Code/meta-think/ai-sdlc/orchestrator/src/validate-agent-output.ts` — schema-rejection of malformed agent JSON returns.

## Notes and Caveats

- **Version reporting is multi-source.** The plugin's `plugin.json` (v0.8.1) and the `.claude-plugin/marketplace.json` (v0.8.1 at repo root, v0.7.0 inside `ai-sdlc-plugin/.claude-plugin/`) disagree slightly because the inner marketplace is a local-dev surface. The `orchestrator` package version is 0.9.0. The *spec* version is `v1alpha1`. There is no single "framework version".
- **The `ai-sdlc-plugin/plugin.json` at the plugin root and `ai-sdlc-plugin/.claude-plugin/plugin.json` are both present but slightly different**: the root form carries `check-plugin-version.sh` as a second SessionStart hook AND a Write|Edit matcher PreToolUse entry that the `.claude-plugin/` variant lacks. Downstream agents should treat the root form as canonical (it's referenced by the root `.claude-plugin/marketplace.json`).
- **There are *two* near-identical SKILL files** at `ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md` and `.claude/skills/ai-sdlc-governance/SKILL.md`. The plugin version is longer and includes the cross-harness review table; the project version omits it. Both declare `autoContext: true`.
- **There are *two* near-identical `detect-patterns.md` files** (one in `ai-sdlc-plugin/commands/`, one in `.claude/commands/`) and *two* near-identical `fix-pr.md` files; the project-side `fix-pr.md` is hardcoded to `--repo ai-sdlc-framework/ai-sdlc` while the plugin version is repo-agnostic.
- **The `ai-sdlc-plugin/commands/execute.md` is ≥1000 lines.** Only the top ~100 lines were read for this structural pass — the body itself is a deep target for the assumption + pattern + interception analyses.
- **The `orchestrator/` package contains ~140 .ts files** spanning many cross-cutting subsystems (cost-governance, design-system, audit, dispatch, deploy targets, reconcilers). Only a subset are directly relevant to agent-cognition analysis; downstream agents should prioritise `runners/`, `harness/`, `runtime/`, `validate-agent-output.ts`, `runtime/attestations.ts`, and `sa-scoring/`.
- **RFC numbering has gaps** (no RFC-0020, RFC-0021, RFC-0027 in the filesystem). The `Registry` table in `spec/rfcs/README.md` is the canonical source — it includes reservations.
- **The autonomous orchestrator and TUI ship behind feature flags** (`AI_SDLC_AUTONOMOUS_ORCHESTRATOR=experimental`, `AI_SDLC_TUI=experimental`, `AI_SDLC_DEPS_COMPOSITION=1`). They are NOT default-on; promotion runbooks live under `docs/operations/*-promotion.md`.
- **No `Plugin Subagents cannot use the Agent tool` is enforced server-side** — it's an observed Claude Code platform constraint (AISDLC-69.2 test). The framework worked around it by moving orchestration logic into the `execute.md` slash command body running in the main session.
- **Discrepancy between docs and implementation**: the project-side `.claude/skills/ai-sdlc-governance/SKILL.md` claims hook scripts live at `.claude/hooks/enforce-blocked-actions.sh`, but most enforcement actually lives at `ai-sdlc-plugin/hooks/`. The project-side `.claude/hooks/` only carries a partial mirror (`collect-tool-sequence`, `enforce-blocked-actions`). For plugin-installed users, the plugin paths are authoritative; for non-plugin users, `.claude/settings.json` proxies to the plugin's hook scripts via `$CLAUDE_PROJECT_DIR/ai-sdlc-plugin/hooks/`.
- **`mcp-advisor/` is a separate MCP server** distinct from the plugin's MCP server at `ai-sdlc-plugin/mcp-server/`; its purpose was not inspected in this structural pass — flagged for downstream attention.
- **`dashboard/` is a Next.js app** (`next.config.mjs`, `app/`, `components/`, `lib/`, `types/`); the live operator surface listed in README is the TUI (`pipeline-cli/bin/cli-tui.mjs`), not this web dashboard. The relationship between the two was not deeply mapped.
- **The `.github/workflows/__tests__/` directory exists** alongside the workflows — workflow yaml is tested. Not inventoried per-test in this pass.
