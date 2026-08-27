# Framework Report: OpenSpec

## Metadata
- **Name**: OpenSpec (`@fission-ai/openspec`)
- **Version**: 1.3.1 (verified in `OpenSpec/package.json`)
- **Source**: `./OpenSpec` (GitHub: Fission-AI/OpenSpec, https://www.npmjs.com/package/@fission-ai/openspec)
- **Date Analyzed**: 2026-05-07
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

OpenSpec is an "AI-native system for spec-driven development" (per `package.json` description) that distributes a TypeScript CLI (`openspec`, Node.js ≥20.19.0) which installs **agent-facing skills and slash commands** into 25+ AI coding tools. It introduces a lightweight `openspec/` directory in the user's project containing two parallel concepts: a long-lived **specs/** source of truth and short-lived **changes/** folders that hold delta-spec proposals. The README explicitly frames OpenSpec's stance as "fluid not rigid · iterative not waterfall · easy not complex · brownfield-first · scalable from personal projects to enterprises", positioning itself as the lighter, more iterative alternative to GitHub's Spec Kit and AWS Kiro.

Conceptually OpenSpec is a **schema-driven, dependency-graph-based artifact workflow** wrapped in slash commands. A workflow `schema` (default `spec-driven`: `proposal → specs → design → tasks`) defines a DAG of artifacts; the CLI exposes JSON status/instruction queries that agent-side skills call to discover what's "ready", "blocked", or "done"; and an instruction loader injects project-level `<context>` and per-artifact `<rules>` into every templated artifact request.

### Theory of Agent Failure

OpenSpec's prompts and docs imply agents fail when they:

1. **Build from chat-history vibes** — "AI coding assistants are powerful but unpredictable when requirements live only in chat history" (`README.md`). The whole point of the spec layer is to lock intent before code.
2. **Skip dependencies / build out of order** — every workflow skill (`continue`, `apply`, `propose`, `ff`) re-runs `openspec status --json` and reads dependency artifacts before creating or implementing anything; the artifact graph has explicit `blocked`/`ready`/`done` states.
3. **Inline implementation detail into specs** — `openspec/config.yaml` for the project's own self-host explicitly tells specs to "describe the experience, observable behavior, and product contract" and route mechanism into design/tasks.
4. **Copy framework scaffolding into outputs** — every workflow template repeats: "`context` and `rules` are constraints for YOU, not content for the file. Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact." This is interception against agents that mirror their own prompts.
5. **Conflate exploration with implementation** — `getExploreSkillTemplate` is unusually emphatic: "Explore mode is for thinking, not implementing. You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. … This is a stance, not a workflow."
6. **Auto-pick changes / fabricate state** — selection skills (`continue`, `apply`, `verify`, `archive`, `sync`, `bulk-archive`) all repeat: "Do NOT guess or auto-select a change. Always let the user choose."
7. **Silently lose data on parallel deltas** — `openspec-parallel-merge-plan.md` documents that today's "replace-only" archive can drop sibling scenarios when two changes touch the same requirement; OpenSpec treats this as a known agent-failure surface that needs fingerprints, rebase, and conflict markers.
8. **Leak past-decision rationale** — `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` and `openspec/changes/workspace-reimplementation-roadmap/README.md` are explicit: "future sessions [should] not depend on chat history" and force findings into OpenSpec artifacts.

### Theory of Agent Success

OpenSpec believes agents succeed when they:

1. **Query a CLI for ground truth, not assume it** — every skill says "run `openspec status --json` … parse the JSON … then act based on status".
2. **Operate over discrete, auditable artifacts** — proposal, specs, design, tasks are separate files that can be reviewed independently, edited fluidly, and merged as deltas.
3. **Work in dependency order but without phase gates** — "Dependencies are enablers, not gates" (`docs/concepts.md`); agents create the next *ready* artifact regardless of whether earlier human-facing "phases" are complete.
4. **Treat schema/template/context as the contract** — the schema's `instruction` field, template scaffold, project `<context>`, and per-artifact `<rules>` are the only authoritative scaffolding; agents fill blanks rather than invent structure.
5. **Maintain checkbox accountability for tasks** — `tasks.md` checkboxes (`- [ ]` → `- [x]`) are the single source of truth for apply/verify/archive progress.
6. **Pause and ask, don't guess** — apply/continue/explore all enumerate "Pause if … task unclear / design issue / blocker / user interrupts / context critically unclear".

### Prescriptive vs. Advisory

**Hybrid: structurally prescriptive, philosophically advisory.** OpenSpec's CLI and JSON contract are rigid: artifacts have a strict markdown grammar (`### Requirement:`, `#### Scenario:`, `## ADDED|MODIFIED|REMOVED|RENAMED Requirements`), a Zod-validated `validator.ts` enforces it, and skills uniformly funnel through `openspec status --json` / `openspec instructions <id> --json`. Yet the prompts repeatedly emphasize fluidity ("actions, not phases"; "update any artifact anytime"; "no phase gates"; explore is "a stance, not a workflow"), and the `core` profile deliberately collapses the multi-step `new → continue/ff → apply → verify → archive` loop into the four commands `propose`, `explore`, `apply`, `archive` (with `sync` as optional). Verify is explicitly non-blocking ("Verify won't block archive, but it surfaces issues"). Archive only **warns** about incomplete artifacts/tasks rather than failing.

This is markedly less rigid than BMAD (HALT-driven micro-step files, frozen-after-approval tags) and Spec Kit (constitution check gates, NEEDS CLARIFICATION caps), but more structured than free-form Claude Code skills. OpenSpec's distinguishing prescriptive teeth are at the **artifact format** layer (Zod schemas, markdown parser) and the **JSON contract** between CLI and skill, not at the **process** layer.

## Structure

### Directory Layout
```
OpenSpec/
├── .actrc                              # nektos/act runner config (single line)
├── .changeset/                         # Changesets release tooling
│   ├── README.md
│   ├── config.json
│   ├── clarify-bun-node-runtime.md     # pending changesets
│   ├── kind-rings-notice.md
│   └── sync-default-core.md
├── .coderabbit.yaml                    # CodeRabbit AI review config (chill profile)
├── .devcontainer/
│   ├── README.md
│   └── devcontainer.json
├── .github/
│   ├── CODEOWNERS                      # @TabishB
│   └── workflows/
│       ├── README.md
│       ├── ci.yml                      # Cross-platform CI
│       └── release-prepare.yml
├── .gitignore
├── AGENTS.md                           # EMPTY (0 bytes — see Notes & Caveats)
├── CHANGELOG.md                        # Changesets-generated; goes back to early 0.x
├── LICENSE                             # MIT
├── MAINTAINERS.md                      # Tabish Bidiwale (lead), Hari Krishnan (advisor)
├── README.md                           # Current: OPSX-first, philosophy + comparisons
├── README_OLD.md                       # Pre-OPSX README, kept for reference
├── WORKSPACE_REIMPLEMENTATION_DIRECTION.md   # Multi-repo workspace product direction
├── WORKSPACE_REIMPLEMENTATION_START_HERE.md  # Fresh-agent entry point
├── openspec-parallel-merge-plan.md     # Engineering remediation plan for delta merge
├── package.json                        # @fission-ai/openspec @ 1.3.1, bin: openspec
├── package-lock.json
├── pnpm-lock.yaml                      # pnpm is the canonical PM (build.js uses it)
├── tsconfig.json
├── vitest.config.ts
├── vitest.setup.ts
├── eslint.config.js                    # bans @inquirer/* static imports (issue #367)
├── build.js                            # Plain tsc wrapper into dist/
├── flake.nix / flake.lock              # Nix flake exposing the openspec binary
│
├── assets/                             # README images / SVG logos
│   ├── openspec_bg.png
│   ├── openspec_dashboard.png
│   ├── openspec_pixel_dark.svg
│   └── openspec_pixel_light.svg
│
├── bin/
│   └── openspec.js                     # 3-line shim → ../dist/cli/index.js
│
├── docs/                               # User-facing documentation
│   ├── cli.md                          # Terminal command reference (~28 KB)
│   ├── commands.md                     # Slash commands reference (~20 KB)
│   ├── concepts.md                     # Big-picture mental model (~32 KB)
│   ├── customization.md                # Project config + custom schemas
│   ├── getting-started.md              # First-change walkthrough
│   ├── installation.md                 # Install matrix
│   ├── migration-guide.md              # Legacy → OPSX migration (~19 KB)
│   ├── multi-language.md               # Inject "Language: ..." via context
│   ├── opsx.md                         # OPSX architecture deep dive (~33 KB)
│   ├── supported-tools.md              # 25+ tool path matrix
│   └── workflows.md                    # Patterns: quick / exploratory / parallel
│
├── openspec/                           # Self-hosting: OpenSpec specs about itself
│   ├── config.yaml                     # Project context + rules used during dev
│   ├── specs/                          # 38 capability specs (cli-*, opsx-*, …)
│   │   ├── ai-tool-paths/spec.md
│   │   ├── artifact-graph/spec.md
│   │   ├── change-creation/spec.md
│   │   ├── ci-nix-validation/spec.md
│   │   ├── cli-archive/spec.md
│   │   ├── cli-artifact-workflow/spec.md      # 12 KB — large
│   │   ├── cli-change/spec.md
│   │   ├── cli-completion/spec.md
│   │   ├── cli-config/spec.md
│   │   ├── cli-feedback/spec.md
│   │   ├── cli-init/spec.md                   # 11 KB — large
│   │   ├── cli-list/spec.md
│   │   ├── cli-show/spec.md
│   │   ├── cli-spec/spec.md
│   │   ├── cli-update/spec.md
│   │   ├── cli-validate/spec.md
│   │   ├── cli-view/spec.md
│   │   ├── command-generation/spec.md
│   │   ├── config-loading/spec.md
│   │   ├── context-injection/spec.md
│   │   ├── docs-agent-instructions/spec.md
│   │   ├── global-config/spec.md
│   │   ├── instruction-loader/spec.md
│   │   ├── legacy-cleanup/spec.md
│   │   ├── openspec-conventions/spec.md       # The meta-spec
│   │   ├── opsx-archive-skill/spec.md
│   │   ├── opsx-onboard-skill/spec.md
│   │   ├── opsx-verify-skill/spec.md
│   │   ├── rules-injection/spec.md
│   │   ├── schema-fork-command/spec.md
│   │   ├── schema-init-command/spec.md
│   │   ├── schema-resolution/spec.md
│   │   ├── schema-validate-command/spec.md
│   │   ├── schema-which-command/spec.md
│   │   ├── specs-sync-skill/spec.md
│   │   ├── telemetry/spec.md
│   │   ├── workspace-foundation/spec.md
│   │   ├── workspace-links/spec.md
│   │   └── workspace-open/spec.md
│   ├── changes/                        # 17 active change folders + archive/
│   │   ├── IMPLEMENTATION_ORDER.md     # Manual stack ordering note
│   │   ├── add-artifact-regeneration-support/
│   │   ├── add-change-stacking-awareness/    # has proposal + tasks + specs/
│   │   ├── add-global-install-scope/
│   │   ├── add-qa-smoke-harness/
│   │   ├── add-tool-command-surface-capabilities/
│   │   ├── archive/                    # ~80 historical changes (dated)
│   │   ├── fix-opencode-commands-directory/
│   │   ├── graceful-status-no-changes/
│   │   ├── schema-alias-support/
│   │   ├── simplify-skill-installation/
│   │   ├── unify-template-generation-pipeline/
│   │   ├── workspace-apply-repo-slice/
│   │   ├── workspace-change-planning/
│   │   ├── workspace-reimplementation-roadmap/
│   │   │   ├── README.md
│   │   │   ├── POC_REFERENCE_GUIDE.md
│   │   │   └── proposal.md
│   │   └── workspace-verify-and-archive/
│   └── explorations/                   # Long-form design notes (5 files)
│       ├── explore-workflow-ux.md
│       ├── workspace-architecture.md          # 33 KB
│       ├── workspace-roadmap.md
│       ├── workspace-user-journeys.md         # 53 KB
│       └── workspace-ux-simplification.md
│
├── schemas/                            # Built-in workflow schemas
│   └── spec-driven/
│       ├── schema.yaml                 # Default 4-artifact DAG + apply step
│       └── templates/
│           ├── proposal.md             # Why / What Changes / Capabilities / Impact
│           ├── spec.md                 # ADDED Requirements scaffold
│           ├── design.md               # Context / Goals / Decisions / Risks
│           └── tasks.md                # Numbered checkbox list
│
├── scripts/
│   ├── README.md
│   ├── pack-version-check.mjs          # Pre-publish version sanity check
│   ├── postinstall.js                  # One-line tip about completions; opt-in
│   ├── test-postinstall.sh
│   └── update-flake.sh                 # Refresh nix flake hashes
│
├── src/                                # CLI / TypeScript source (THE ENGINE)
│   ├── index.ts                        # Re-exports
│   ├── cli/
│   │   └── index.ts                    # Commander entrypoint, telemetry hooks
│   ├── commands/                       # Top-level CLI subcommands
│   │   ├── change.ts
│   │   ├── completion.ts
│   │   ├── config.ts                   # 21 KB — registerConfigCommand
│   │   ├── feedback.ts
│   │   ├── schema.ts                   # 30 KB — schema init/fork/validate/which
│   │   ├── show.ts
│   │   ├── spec.ts
│   │   ├── validate.ts
│   │   ├── workspace.ts                # 27 KB — workspace setup/link/open/doctor
│   │   ├── workflow/                   # JSON-emitting helpers for skills
│   │   │   ├── index.ts
│   │   │   ├── instructions.ts         # 14 KB — emits the skill-side JSON contract
│   │   │   ├── new-change.ts
│   │   │   ├── schemas.ts
│   │   │   ├── shared.ts
│   │   │   ├── status.ts               # `openspec status --change … --json`
│   │   │   └── templates.ts
│   │   └── workspace/                  # Workspace command pieces
│   │       ├── open.ts
│   │       ├── operations.ts           # 20 KB
│   │       ├── selection.ts
│   │       └── types.ts
│   ├── core/                           # Domain logic
│   │   ├── archive.ts                  # 13 KB — buildUpdatedSpec + move
│   │   ├── available-tools.ts
│   │   ├── command-generation/         # Per-tool slash command emitters
│   │   │   ├── adapters/               # 27 tool adapters (claude, cursor, …)
│   │   │   ├── generator.ts
│   │   │   ├── index.ts
│   │   │   ├── registry.ts
│   │   │   └── types.ts
│   │   ├── completions/                # Shell completions (bash/zsh/fish/pwsh)
│   │   │   ├── command-registry.ts     # 15 KB
│   │   │   ├── completion-provider.ts
│   │   │   ├── factory.ts
│   │   │   ├── generators/             # 4 shell-specific generators
│   │   │   ├── installers/             # 4 shell-specific installers
│   │   │   ├── templates/              # 4 shell-specific templates
│   │   │   └── types.ts
│   │   ├── config-prompts.ts
│   │   ├── config-schema.ts            # AI tool registry, marker constants
│   │   ├── config.ts                   # AI_TOOLS array — 28 entries
│   │   ├── converters/json-converter.ts
│   │   ├── global-config.ts            # XDG dirs, profile + delivery resolution
│   │   ├── index.ts
│   │   ├── init.ts                     # 28 KB — `openspec init` (skill installer)
│   │   ├── legacy-cleanup.ts           # 23 KB — detects+removes pre-OPSX files
│   │   ├── list.ts
│   │   ├── migration.ts                # Migrates pre-1.2 installs to profile system
│   │   ├── parsers/
│   │   │   ├── change-parser.ts
│   │   │   ├── markdown-parser.ts
│   │   │   ├── requirement-blocks.ts   # Delta-spec parser (### Requirement:)
│   │   │   └── spec-structure.ts
│   │   ├── profile-sync-drift.ts       # Detects when project is out of profile sync
│   │   ├── profiles.ts                 # CORE_WORKFLOWS + ALL_WORKFLOWS
│   │   ├── project-config.ts           # Reads openspec/config.yaml (Zod)
│   │   ├── schemas/                    # Zod schemas for spec/change validation
│   │   │   ├── base.schema.ts
│   │   │   ├── change.schema.ts
│   │   │   ├── spec.schema.ts
│   │   │   └── index.ts
│   │   ├── shared/
│   │   │   ├── index.ts
│   │   │   ├── skill-generation.ts     # getSkillTemplates / generateSkillContent
│   │   │   └── tool-detection.ts
│   │   ├── specs-apply.ts              # 17 KB — sync deltas into main specs
│   │   ├── styles/palette.ts
│   │   ├── templates/
│   │   │   ├── index.ts
│   │   │   ├── skill-templates.ts      # Re-exports the 11 workflow templates
│   │   │   ├── types.ts                # SkillTemplate / CommandTemplate types
│   │   │   └── workflows/              # ★ AGENT-FACING PROMPT BODIES ★
│   │   │       ├── apply-change.ts
│   │   │       ├── archive-change.ts
│   │   │       ├── bulk-archive-change.ts
│   │   │       ├── continue-change.ts
│   │   │       ├── explore.ts
│   │   │       ├── feedback.ts
│   │   │       ├── ff-change.ts
│   │   │       ├── new-change.ts
│   │   │       ├── onboard.ts
│   │   │       ├── propose.ts
│   │   │       ├── sync-specs.ts
│   │   │       └── verify-change.ts
│   │   ├── update.ts                   # 26 KB — `openspec update` (re-installer)
│   │   ├── validation/
│   │   │   ├── constants.ts
│   │   │   ├── types.ts
│   │   │   └── validator.ts            # 17 KB — Zod + custom rule applier
│   │   ├── view.ts                     # Interactive `openspec view` dashboard
│   │   ├── workspace/                  # Multi-repo workspace primitives
│   │   │   ├── foundation.ts           # 16 KB
│   │   │   ├── link-input.ts
│   │   │   ├── open-surface.ts
│   │   │   ├── openers.ts
│   │   │   └── index.ts
│   │   └── artifact-graph/             # ★ THE OPSX DAG ENGINE ★
│   │       ├── graph.ts                # ArtifactGraph (topo sort + ready/blocked)
│   │       ├── index.ts
│   │       ├── instruction-loader.ts   # 11 KB — wraps template + ctx + rules
│   │       ├── outputs.ts
│   │       ├── resolver.ts             # Schema lookup (project / user / package)
│   │       ├── schema.ts               # Zod schema for schema.yaml
│   │       ├── state.ts                # detectCompleted (filesystem existence)
│   │       └── types.ts
│   ├── prompts/
│   │   └── searchable-multi-select.ts  # UI helper (NOT agent-facing prompts!)
│   ├── telemetry/
│   │   ├── config.ts                   # PostHog config + opt-out paths
│   │   └── index.ts                    # trackCommand / shutdown
│   ├── ui/
│   │   ├── ascii-patterns.ts
│   │   └── welcome-screen.ts
│   └── utils/
│       ├── change-metadata.ts          # Reads .openspec.yaml, schema resolution
│       ├── change-utils.ts
│       ├── command-references.ts
│       ├── file-system.ts
│       ├── index.ts
│       ├── interactive.ts
│       ├── item-discovery.ts
│       ├── match.ts
│       ├── shell-detection.ts
│       └── task-progress.ts
│
└── test/                               # Vitest suite (mostly CLI/structural)
    ├── cli-e2e/
    ├── commands/                       # 18 test files
    ├── core/                           # 26+ test files inc. legacy-cleanup
    ├── fixtures/
    ├── helpers/
    ├── prompts/
    ├── specs/
    ├── telemetry/
    └── utils/
```

### Component Inventory

#### Agent Definitions

OpenSpec does **not** define named agent personas. Instead it ships **11 generated skills** (one per workflow command) that are installed into each AI tool's skill directory (`.claude/skills/`, `.cursor/skills/`, etc.) at `openspec init` time. Each skill = a YAML-fronted Markdown file generated from a TypeScript template.

| File | Skill name | Purpose |
|------|------|---------|
| `src/core/templates/workflows/propose.ts` | `openspec-propose` | One-step: scaffold change + create all apply-required artifacts in dependency order. Default in `core` profile. |
| `src/core/templates/workflows/explore.ts` | `openspec-explore` | "Stance, not a workflow." Read-only thinking partner; allowed to create OpenSpec artifacts but never application code. Default in `core`. |
| `src/core/templates/workflows/new-change.ts` | `openspec-new-change` | Scaffold change folder + show first artifact instructions only; STOP. Expanded only. |
| `src/core/templates/workflows/continue-change.ts` | `openspec-continue-change` | Create exactly ONE next ready artifact, then STOP. Expanded only. |
| `src/core/templates/workflows/ff-change.ts` | `openspec-ff-change` | Loop: create all `applyRequires` artifacts in order, with TodoWrite tracking. Expanded only. |
| `src/core/templates/workflows/apply-change.ts` | `openspec-apply-change` | Read context files, walk `tasks.md` checkboxes, mark `[x]`. Default in `core`. |
| `src/core/templates/workflows/sync-specs.ts` | `openspec-sync-specs` | Agent-driven intelligent merge of delta specs into main `specs/`. Default in `core`. |
| `src/core/templates/workflows/archive-change.ts` | `openspec-archive-change` | Selection prompt → completion checks → optional sync → `mv` to `archive/YYYY-MM-DD-<name>/`. Default in `core`. |
| `src/core/templates/workflows/bulk-archive-change.ts` | `openspec-bulk-archive-change` | Multi-select; agentic conflict resolution by inspecting codebase. Expanded only. |
| `src/core/templates/workflows/verify-change.ts` | `openspec-verify-change` | Three-dimension audit: Completeness / Correctness / Coherence; CRITICAL/WARNING/SUGGESTION. Expanded only. |
| `src/core/templates/workflows/onboard.ts` | `openspec-onboard` | 11-phase guided tutorial doing real work in user's codebase. Expanded only. |
| `src/core/templates/workflows/feedback.ts` | `feedback` | Anonymizes + drafts user feedback for `openspec feedback`. Always installed (special). |

The closest thing to a global "agent rules" file is **the project-level `openspec/config.yaml` `context` + `rules` blocks** (`src/core/project-config.ts`, see `OpenSpec/openspec/config.yaml` for the dogfood example). These are injected via `<context>` and `<rules>` XML wrappers into every artifact creation request by `instruction-loader.ts`.

Note: `OpenSpec/AGENTS.md` exists at root but is **0 bytes**. The legacy `openspec/AGENTS.md` workflow trigger has been deliberately deleted as part of the OPSX migration (see `src/core/legacy-cleanup.ts:413-422`).

#### Skills / Capabilities

Same 11 skill files as above. Type column distinguishes **Rigid** (fixed step list with `STOP after N`), **Loop** (iterative until a condition), **Stance** (no fixed steps; behavioral guardrails only), and **Process** (multi-step but tolerant of variation).

| File | Name | Type | Purpose |
|------|------|------|---------|
| `src/core/templates/workflows/explore.ts` | `openspec-explore` | Stance | Thinking-partner posture; "no fixed steps, no required sequence, no mandatory outputs" |
| `src/core/templates/workflows/new-change.ts` | `openspec-new-change` | Rigid (6 steps, STOP) | Scaffold + show first artifact only |
| `src/core/templates/workflows/continue-change.ts` | `openspec-continue-change` | Rigid (4 steps, ONE artifact) | Pick first `ready` artifact, create it, STOP |
| `src/core/templates/workflows/ff-change.ts` | `openspec-ff-change` | Loop | Iterate until `applyRequires` are all `done` |
| `src/core/templates/workflows/propose.ts` | `openspec-propose` | Loop | Same as ff but creates the change folder first |
| `src/core/templates/workflows/apply-change.ts` | `openspec-apply-change` | Loop | Walk tasks.md, implement+check off; pause-conditions enumerated |
| `src/core/templates/workflows/sync-specs.ts` | `openspec-sync-specs` | Process | Per-capability delta merge; explicit "intelligent merging" guidance |
| `src/core/templates/workflows/verify-change.ts` | `openspec-verify-change` | Process (8 steps) | 3-dimension audit + CRITICAL/WARNING/SUGGESTION report |
| `src/core/templates/workflows/archive-change.ts` | `openspec-archive-change` | Rigid (6 steps) | Selection → checks → sync prompt → mv |
| `src/core/templates/workflows/bulk-archive-change.ts` | `openspec-bulk-archive-change` | Process (9 steps) | Conflict detection + agentic resolution by codebase inspection |
| `src/core/templates/workflows/onboard.ts` | `openspec-onboard` | Rigid (11 phases, EXPLAIN→DO→SHOW→PAUSE) | Tutorial-by-doing on user's actual codebase |

The **schema artifacts themselves** (`schemas/spec-driven/schema.yaml` `instruction:` fields) are also a form of skill-content: they tell the agent how to fill in `proposal.md`, `spec.md`, `design.md`, and `tasks.md`.

#### Orchestration Mechanisms

| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| `openspec status --change <name> --json` | CLI query (skills call it) | Every workflow skill invocation | Returns `{ schemaName, isComplete, applyRequires, artifacts: [{id, status: done|ready|blocked, missingDeps}] }`. Single source of truth for what's next. |
| `openspec instructions <artifactId> --change <name> --json` | CLI query | Before every artifact creation | Returns `{ template, instruction, context, rules, dependencies, unlocks, outputPath }`. The instruction is the orchestration unit. |
| `openspec instructions apply --change <name> --json` | CLI query | apply / verify | Returns `contextFiles` map (artifact-id → file paths) so agents read deps before implementing. |
| Artifact graph (`src/core/artifact-graph/graph.ts`) | DAG engine | At every status/instruction call | Topological sort; computes ready/blocked from filesystem state (`detectCompleted`). |
| State detection by filesystem existence (`src/core/artifact-graph/state.ts`) | Implicit state machine | Each CLI call | `done` = file matching `generates` glob exists; no separate state DB. |
| Project-config injection (`<context>` / `<rules>` XML wrappers) | Pre-prompt injection | Inside every `instructions` JSON response | Project-wide background and per-artifact rules added as separate fields the skill must apply *but not copy*. |
| Skill / command file generation (`openspec init` and `openspec update`) | Install-time generator | User runs CLI | Walks 27 tool adapters in `src/core/command-generation/adapters/` and writes per-tool slash commands + skills. |
| Profile system (`core` vs `custom`) | Install-time policy | `openspec config profile` then `openspec update` | Selects which subset of the 11 workflows get installed. Default `core` = `propose, explore, apply, sync, archive`. |
| Delivery mode (`both` / `skills` / `commands`) | Install-time policy | Global config | Controls whether to emit skills, commands, or both for each tool. |
| Profile-sync drift detection (`src/core/profile-sync-drift.ts`) | Diagnostic | `openspec config list`, `openspec update` | Warns when a project's installed workflow set drifts from the global profile. |
| Legacy cleanup (`src/core/legacy-cleanup.ts`) | One-shot migration | First `openspec init` after upgrade | Detects pre-OPSX command dirs / `openspec/AGENTS.md` / marker blocks in CLAUDE.md / etc., and deletes/strips them with confirmation. |
| `.openspec.yaml` per-change metadata | State file (in change folder) | Set by `openspec new change` | Pins schema + creation date; consulted by `resolveSchemaForChange` to keep a change on its original schema. |
| Telemetry hooks (`preAction` / `postAction` in CLI) | Observability | Every CLI command | PostHog, anonymous, opt-out via `OPENSPEC_TELEMETRY=0` / `DO_NOT_TRACK=1`; auto-disabled in CI. |
| Postinstall tip (`scripts/postinstall.js`) | Install-time | After `npm install` | Prints one-line tip about `openspec completion install`. Silent in CI. |
| Slash-command transformations (`src/utils/command-references.ts`) | String transform | At skill emit time | E.g., transforms `/opsx:propose` to `/opsx-propose` for tools that don't allow `:` (Cursor/Windsurf). |

There are **no session-start hooks, no PreToolUse hooks, no event-driven background agents**. Orchestration is entirely *inside* the slash-command/skill invocation: the agent is responsible for re-running `openspec status --json` after each step.

#### Configuration / Manifests

| File | Purpose |
|------|---------|
| `package.json` | npm package definition; `bin: openspec → ./bin/openspec.js`; `engines.node: >=20.19.0`. |
| `bin/openspec.js` | 3-line shim: `#!/usr/bin/env node` + import `../dist/cli/index.js`. |
| `tsconfig.json` | TS compile config; output → `dist/`. |
| `vitest.config.ts` / `vitest.setup.ts` | Test runner config. |
| `eslint.config.js` | Bans `@inquirer/*` static imports outside `init.ts` to fix pre-commit hangs (issue #367). |
| `build.js` | `tsc` wrapper; cleans `dist/` and runs `pnpm` build. |
| `flake.nix` / `flake.lock` | Nix flake exposing `openspec` binary; supports x86_64/aarch64 linux/darwin. |
| `.changeset/config.json` | Changesets config for release notes. |
| `.coderabbit.yaml` | CodeRabbit AI review config (`profile: chill`, auto-review on every base branch). |
| `.devcontainer/devcontainer.json` | VS Code devcontainer setup. |
| `.github/workflows/ci.yml` | Cross-platform CI matrix (Linux/macOS/Windows). |
| `.github/workflows/release-prepare.yml` | Changesets-driven release PR. |
| `.github/CODEOWNERS` | `* @TabishB`. |
| `schemas/spec-driven/schema.yaml` | Default workflow schema (4 artifacts + apply phase). |
| `schemas/spec-driven/templates/{proposal,spec,design,tasks}.md` | Markdown scaffolds with HTML-comment guidance. |
| `src/core/config.ts` | `AI_TOOLS` registry: 28 supported tools with `skillsDir`, `successLabel`, optional `detectionPaths`. |
| `src/core/global-config.ts` | XDG-compliant resolution of `~/.config/openspec/config.json` (profile, delivery, workflows). |
| `src/core/project-config.ts` | Zod-validated reader for `openspec/config.yaml` (schema, context, rules). |
| `src/core/profiles.ts` | `CORE_WORKFLOWS` (5) and `ALL_WORKFLOWS` (11) constants. |
| `src/core/schemas/{base,change,spec}.schema.ts` | Zod schemas for OpenSpec markdown artifacts. |
| `src/core/artifact-graph/schema.ts` | Zod schema for user-authored `schema.yaml`. |
| `openspec/config.yaml` | OpenSpec's own dogfood config (cross-platform paths, product-language rules). |
| `openspec/changes/<name>/.openspec.yaml` | Per-change schema pin + creation date. |
| `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` | Active design doc steering the multi-repo workspace reimplementation (build-order discipline, "workspace visibility ≠ change commitment" rule). |
| `WORKSPACE_REIMPLEMENTATION_START_HERE.md` | Grep-friendly fresh-agent entry point. |
| `openspec-parallel-merge-plan.md` | Engineering remediation plan for parallel delta data-loss bug. |
| `openspec/changes/IMPLEMENTATION_ORDER.md` | Manual ordering note (workaround for missing change-stacking metadata). |

#### Platform Adapters

OpenSpec's most distinctive surface area is the **27 per-tool command adapter files** in `src/core/command-generation/adapters/`. Each adapter exports a `ToolCommandAdapter` with `getFilePath(commandId)` and `formatFile(content)`. Skills (the SKILL.md form) are tool-agnostic and installed into `<skillsDir>/skills/openspec-*/SKILL.md`; commands are tool-specific.

| Platform (id) | Adapter | Skills install path | Command install path | Command transform notes |
|---------------|---------|---------------------|----------------------|--------------------------|
| Amazon Q (`amazon-q`) | `adapters/amazon-q.ts` | `.amazonq/skills/openspec-*/SKILL.md` | `.amazonq/prompts/opsx-<id>.md` | hyphen form |
| Antigravity (`antigravity`) | `adapters/antigravity.ts` | `.agent/skills/...` | `.agent/workflows/opsx-<id>.md` | hyphen |
| Auggie (`auggie`) | `adapters/auggie.ts` | `.augment/skills/...` | `.augment/commands/opsx-<id>.md` | hyphen |
| IBM Bob Shell (`bob`) | `adapters/bob.ts` | `.bob/skills/...` | `.bob/commands/opsx-<id>.md` | hyphen |
| Claude Code (`claude`) | `adapters/claude.ts` | `.claude/skills/...` | `.claude/commands/opsx/<id>.md` | colon-style `/opsx:<id>`; YAML frontmatter w/ tags array |
| Cline (`cline`) | `adapters/cline.ts` | `.cline/skills/...` | `.clinerules/workflows/opsx-<id>.md` | hyphen; commands live in `.clinerules/`, skills in `.cline/` (split tree) |
| CodeBuddy (`codebuddy`) | `adapters/codebuddy.ts` | `.codebuddy/skills/...` | `.codebuddy/commands/opsx/<id>.md` | colon-style |
| Codex (`codex`) | `adapters/codex.ts` | `.codex/skills/...` | `$CODEX_HOME/prompts/opsx-<id>.md` (global, not project) | hyphen; uses env var path |
| Continue (`continue`) | `adapters/continue.ts` | `.continue/skills/...` | `.continue/prompts/opsx-<id>.prompt` | hyphen; `.prompt` extension |
| CoStrict (`costrict`) | `adapters/costrict.ts` | `.cospec/skills/...` | `.cospec/openspec/commands/opsx-<id>.md` | hyphen |
| Crush (`crush`) | `adapters/crush.ts` | `.crush/skills/...` | `.crush/commands/opsx/<id>.md` | colon-style |
| Cursor (`cursor`) | `adapters/cursor.ts` | `.cursor/skills/...` | `.cursor/commands/opsx-<id>.md` | hyphen |
| Factory Droid (`factory`) | `adapters/factory.ts` | `.factory/skills/...` | `.factory/commands/opsx-<id>.md` | hyphen |
| ForgeCode (`forgecode`) | (none — skills only) | `.forge/skills/...` | not generated | use `/openspec-*` skill invocation |
| Gemini CLI (`gemini`) | `adapters/gemini.ts` | `.gemini/skills/...` | `.gemini/commands/opsx/<id>.toml` | TOML format |
| GitHub Copilot (`github-copilot`) | `adapters/github-copilot.ts` | `.github/skills/...` | `.github/prompts/opsx-<id>.prompt.md` | IDE-extensions only; CLI doesn't read these |
| iFlow (`iflow`) | `adapters/iflow.ts` | `.iflow/skills/...` | `.iflow/commands/opsx-<id>.md` | hyphen |
| Junie (`junie`) | `adapters/junie.ts` | `.junie/skills/...` | `.junie/commands/opsx-<id>.md` | hyphen |
| Kilo Code (`kilocode`) | `adapters/kilocode.ts` | `.kilocode/skills/...` | `.kilocode/workflows/opsx-<id>.md` | hyphen |
| Kimi CLI (`kimi`) | (none — skills only) | `.kimi/skills/...` | not generated | use `/skill:openspec-*` |
| Kiro (`kiro`) | `adapters/kiro.ts` | `.kiro/skills/...` | `.kiro/prompts/opsx-<id>.prompt.md` | hyphen |
| Lingma (`lingma`) | `adapters/lingma.ts` | `.lingma/skills/...` | `.lingma/commands/opsx/<id>.md` | colon-style |
| OpenCode (`opencode`) | `adapters/opencode.ts` | `.opencode/skills/...` | `.opencode/commands/opsx-<id>.md` | hyphen |
| Pi (`pi`) | `adapters/pi.ts` | `.pi/skills/...` | `.pi/prompts/opsx-<id>.md` | hyphen |
| Qoder (`qoder`) | `adapters/qoder.ts` | `.qoder/skills/...` | `.qoder/commands/opsx/<id>.md` | colon-style |
| Qwen Code (`qwen`) | `adapters/qwen.ts` | `.qwen/skills/...` | `.qwen/commands/opsx-<id>.toml` | TOML format |
| RooCode (`roocode`) | `adapters/roocode.ts` | `.roo/skills/...` | `.roo/commands/opsx-<id>.md` | hyphen |
| Trae (`trae`) | (none — skills only) | `.trae/skills/...` | not generated | use `/openspec-*` |
| Windsurf (`windsurf`) | `adapters/windsurf.ts` | `.windsurf/skills/...` | `.windsurf/workflows/opsx-<id>.md` | hyphen |

Common extras:
- AGENTS.md "compatible" tools (Amp, Jules) are an opt-in fallback in `AI_TOOLS` (`{ value: 'agents', available: false }`), legacy-only.
- 4 shell-completion generators (bash/zsh/fish/powershell) under `src/core/completions/{generators,installers,templates}/`.
- Nix flake (`flake.nix`) for reproducible installs across `x86_64-linux`, `aarch64-linux`, `x86_64-darwin`, `aarch64-darwin`.

## Key Observations

### Instruction Priority Scheme

OpenSpec has an **implicit four-layer priority** instead of a declared hierarchy:

1. **CLI-emitted JSON contract** — what `openspec status --json` and `openspec instructions --json` return is the unilateral source of truth for what to do next, where to write, and which deps to read. Skills repeatedly say "**Use contextFiles from CLI output, don't assume specific file names**" (`apply-change.ts`).
2. **Schema-level `instruction` field** — each artifact in `schema.yaml` carries a multi-paragraph `instruction:` (see `schemas/spec-driven/schema.yaml`) that the loader hands to the agent verbatim. This contains the prescriptive "use ADDED/MODIFIED/REMOVED/RENAMED, scenarios MUST use exactly 4 hashtags" rules.
3. **Project `<context>` and `<rules>`** — injected into every artifact instruction via `instruction-loader.generateInstructions`. Context applies to all artifacts; rules apply per-artifact ID. Multiple skill prompts emphasize: "constraints for YOU, not content for the file. Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact."
4. **Skill body / command body text** — the `instructions` (skill) or `content` (slash command) string in each `workflows/*.ts`. This is the agent's own playbook.

There is **no explicit "user instructions override system prompt" hierarchy**. The closest substitute is human-in-the-loop authority via `AskUserQuestion`: 7 of the 11 skills include guardrails like "**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose." The user is consulted on selection ambiguity and unclear context, and is the only one who can override warnings on archive (incomplete artifacts/tasks just produce confirmable warnings, not blocks).

Notably, **verify produces CRITICAL findings but never blocks archive** — the report itself enumerates "Verify won't block archive, but it surfaces issues you might want to address first" (`docs/workflows.md`). This is a deliberate design choice that contrasts sharply with Spec Kit's constitution-check gate or BMAD's HALT conditions.

### Context Management

OpenSpec's context strategy is **JIT context via filesystem state + small inject**, not session-start prefetch.

- **No session-start hooks.** OpenSpec does not run any code at session start. Agents only "see" OpenSpec when they invoke a slash command/skill that calls the CLI.
- **JSON-mediated context handoff.** The skill asks the CLI which dependency files exist and reads them; it does not assume. `apply-change.ts` and `verify-change.ts` use `instructions apply --json` to get a `contextFiles` map keyed by artifact ID rather than hard-coding `proposal.md`/`design.md`/`tasks.md`.
- **`<context>` injection per request.** The project's `openspec/config.yaml` `context:` field (capped at 50 KB by `project-config.ts`) is wrapped in `<context>...</context>` and prepended to every artifact instruction. The migration guide explicitly contrasts this with the legacy `openspec/project.md`: "The new config.yaml context is **actively injected into every OpenSpec planning request**" — i.e., OpenSpec moved from passive context-files-the-agent-might-read to active per-request injection.
- **Per-artifact `<rules>` injection.** `rules.<artifactId>` arrays are injected only for that specific artifact. The loader warns once per session when rules reference unknown artifact IDs.
- **Filesystem as state.** "done" status is computed from file existence (`detectCompleted` in `state.ts`); there is no JSON state file to drift. The artifact graph is recomputed on every CLI call.
- **Schema resolution chain** (in `loadChangeContext`): explicit `--schema` flag > change's `.openspec.yaml` metadata > project `openspec/config.yaml` `schema:` > built-in `spec-driven`. This pins each change to its starting schema even if the project default later changes.
- **Skill body length.** Each workflow template is ~2-15 KB; collectively the 11 OPSX skills + the schema instructions weigh roughly 100 KB of prompt material. There is no compaction or progressive loading mechanism — each skill invocation is self-contained.
- **README guidance to humans.** The README's "Usage Notes" tells users: "OpenSpec works best with high-reasoning models. We recommend Opus 4.5 and GPT 5.2 for both planning and implementation." and "Clear your context before starting implementation and maintain good context hygiene throughout your session." OpenSpec offloads context-window management to the host agent.

### Quality Assurance Model

OpenSpec stacks five complementary QA mechanisms:

1. **Format validation (deterministic, CLI-side).** `Validator` in `src/core/validation/validator.ts` plus `RequirementSchema`/`ScenarioSchema`/`SpecSchema`/`ChangeSchema` (Zod) enforce the markdown grammar. `openspec validate` and the archive command call it. Includes structural checks like duplicate-header detection, hidden-requirement detection inside fenced code blocks (1.3.1), and `findMainSpecStructureIssues`.
2. **Schema-level discipline (prompt-encoded).** Each `instruction:` in `schema.yaml` enumerates pitfalls: "**CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently." and "Common pitfall: Using MODIFIED with partial content loses detail at archive time."
3. **Verify skill (3-dimension audit).** `verify-change.ts` walks **Completeness** (every requirement implemented? every task checked off?), **Correctness** (does code actually match scenarios?), and **Coherence** (does code match design.md decisions?). Issues are tagged CRITICAL/WARNING/SUGGESTION with mandatory actionable recommendations; verify is non-blocking.
4. **Archive guards (warn-not-block).** `archive-change.ts` prompts on incomplete artifacts and incomplete tasks but proceeds with confirmation. The CLI archive (`src/core/archive.ts`) also runs `Validator` on the change before mutating main specs.
5. **Bulk-archive conflict resolution.** When two changes touch the same capability, `bulk-archive-change.ts` performs **agentic** resolution: read deltas, search the codebase for implementation evidence, decide whether to apply one, both (chronological), or neither (warn). This is the most reasoning-heavy QA path in the framework.

Known gap, openly documented: `openspec-parallel-merge-plan.md` describes a real data-loss failure mode where two changes touching the same requirement silently drop scenarios on archive. The plan proposes fingerprints, `openspec change sync`, and conflict markers — none implemented in 1.3.1.

The framework also runs a Vitest CLI suite (~50 test files in `test/`) which is **structural, not behavioral** — it tests CLI scaffolding, parsers, schema resolution, legacy cleanup, archive moves, etc., not LLM behavior.

### Multi-Agent Architecture

OpenSpec is **single-agent with intra-skill subagent escape hatches**, not a multi-agent orchestration framework.

- **No persistent multi-agent topology.** The CLI doesn't spawn agents; the CLI is a passive query/install tool.
- **`opsx:archive` calls `Task` to invoke `openspec-sync-specs`.** Both `archive-change.ts:67` and `archive-change.ts:182` instruct: `Use Task tool (subagent_type: "general-purpose", prompt: "Use Skill tool to invoke openspec-sync-specs for change '<name>'…")` — i.e., the framework piggybacks on the host agent's subagent capability (Claude Code's Task tool) to delegate sync. This is the only documented multi-agent handoff in the prompt set.
- **`opsx:explore` actively forbids agent-spawning of code-writing.** Explore is single-agent read-only.
- **Workspace direction is multi-repo, not multi-agent.** `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` describes coordinating one agent across multiple repos via VS Code multi-root workspaces and per-agent attach mechanisms (`workspace open --agent codex|github-copilot`). This is a coordination surface, not an agent population.
- **Schema-agnostic.** The default `spec-driven` schema is one of presumably many: the system supports `openspec schema init`/`fork`/`validate`/`which`, project-local `openspec/schemas/`, user-global `~/.local/share/openspec/schemas/`, and a documented community-schema model (e.g., `superpowers-bridge` integrating Superpowers execution skills). Multi-agent behavior could be encoded in a third-party schema, but not by core.

### "Fluid not rigid · iterative not waterfall · easy not complex · brownfield-first" — Embodied or Contradicted?

| Slogan | Embodied where | Contradicted / qualified where |
|--------|----------------|-------------------------------|
| **Fluid not rigid** | Schema dependencies described as "enablers, not gates"; verify is non-blocking; archive is warn-not-block; explore is "a stance, not a workflow"; users can edit any artifact mid-flow | The artifact markdown grammar is **strictly** enforced by Zod + custom validator (e.g., 4-hashtag scenarios fail silently if violated); `.openspec.yaml` pins schema per change; the JSON contract between skill and CLI is rigid |
| **Iterative not waterfall** | `apply-change.ts` "Fluid Workflow Integration" section explicitly says "Allows artifact updates: If implementation reveals design issues, suggest updating artifacts - not phase-locked, work fluidly"; `docs/opsx.md` shows the actions-not-phases diagram | The default schema still encodes a topological order (proposal → specs → design → tasks); `applyRequires: [tasks]` blocks apply until tasks exist; `new-change.ts` STOPs after step 5 ("STOP and wait for user direction") |
| **Easy not complex** | One-step `/opsx:propose` collapses the legacy multi-step flow; `core` profile installs only 5 of 11 workflows by default; `openspec init` auto-detects tools; postinstall is silent in CI | `src/core/init.ts` is 28 KB and does legacy detection, migration, profile resolution, tool selection, skill+command emission, and config scaffolding; the `instructions` JSON contract has 9+ fields; bulk-archive's conflict resolution is non-trivial reasoning |
| **Brownfield-first** | Delta specs (`ADDED/MODIFIED/REMOVED/RENAMED`) are the primary spec format; `concepts.md` explicitly: "Most software work isn't building from scratch — it's modifying existing systems"; sync skill targets in-place merge | `openspec-parallel-merge-plan.md` documents that the brownfield delta workflow currently silently drops sibling scenarios on parallel archives — the most brownfield-y use case has the worst data-integrity story today |
| **Scalable from personal projects to enterprises** | Profile + delivery + workflow filters; community schemas; multi-language via context injection; `openspec config profile` per-project; XDG-compliant global config | Workspace support (the multi-repo enterprise story) is explicitly "under active development and is not ready for use yet. Do not build external automation" (`docs/concepts.md`); multi-repo is being reimplemented from a POC |

## Areas for Deep Analysis

### Assumption-Rich Files

Files dense with implicit assumptions about agent capabilities, LLM behavior, or developer/agent collaboration. Pointers prioritized by likely insight density.

- **`OpenSpec/src/core/templates/workflows/explore.ts`** — Explore is OpenSpec's most opinionated stance file. Assumes (1) agents can hold a "thinking partner" mode without sliding into implementation; (2) agents can draw useful ASCII diagrams unprompted; (3) "questions that emerge naturally" can be reliably distinguished from scripted ones; (4) agents can detect "crystallization" of an idea. Lines 13-18 (the IMPORTANT block forbidding implementation) and 282-289 (Guardrails) are concentrated assumption seams.
- **`OpenSpec/src/core/templates/workflows/verify-change.ts`** — Assumes agents can do sophisticated multi-file reasoning across spec ↔ code ↔ design.md without ground truth: keyword search to find requirement implementations, divergence detection, scenario-coverage assessment, design-decision adherence. The "Verification Heuristics" section (lines 147-153) and "Graceful Degradation" (155-160) encode strong assumptions about probabilistic reasoning quality.
- **`OpenSpec/src/core/templates/workflows/sync-specs.ts`** — Assumes agents can do "intelligent merging" of partial deltas into existing specs, distinguish scenarios that should be added vs. replaced, preserve unmentioned content, and remain idempotent. The "Key Principle: Intelligent Merging" block (lines 109-115) explicitly bets that LLMs outperform programmatic merge tools.
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts`** — Most reasoning-heavy file. Assumes agents can (1) detect conflicts via capability-overlap maps, (2) read multiple delta specs and main specs simultaneously, (3) search the codebase for implementation evidence per requirement, (4) classify changes as implemented/not-implemented, (5) sequence conflict resolution chronologically. Examples in lines 166-197 are calibration material for these assumptions.
- **`OpenSpec/src/core/templates/workflows/onboard.ts`** — Assumes agents can scan for TODO/FIXME, missing error handling, untested functions, `any` types; then teach a workflow while doing real work; then narrate without lecturing. The "EXPLAIN → DO → SHOW → PAUSE" pattern (line 557) is a heavy pedagogical assumption about LLM teaching ability.
- **`OpenSpec/src/core/templates/workflows/propose.ts`** + **`ff-change.ts`** — Both assume agents can derive a kebab-case name from a free-form description, parse JSON to find `applyRequires`, manage TodoWrite progress, and decide when an artifact "requires user input". `propose.ts` lines 50-87 + 96-110 are the densest assumption block.
- **`OpenSpec/schemas/spec-driven/schema.yaml`** — The `instruction:` fields (especially the `specs` artifact, lines 34-81) embed deep assumptions about agents understanding RFC-2119 keywords (SHALL/MUST/SHOULD), distinguishing ADDED vs MODIFIED ("If adding new concerns without changing existing behavior, use ADDED instead"), and mechanically copying entire requirement blocks for MODIFIED.
- **`OpenSpec/openspec/specs/openspec-conventions/spec.md`** — Meta-spec encoding the framework's beliefs about how programmatic header-matching, normalization, and behavior-first authoring should work. Especially "Behavior-First Specification Boundary" (lines 16-22) and "Progressive Rigor" (28-37).
- **`OpenSpec/src/core/templates/workflows/feedback.ts`** — Assumes agents can (1) infer relevant context from conversation history, (2) anonymize correctly without losing technical signal, (3) identify "sensitive information" categories. Lines 33-39 and 70-83 are the assumption-rich anonymization rules.
- **`OpenSpec/openspec/explorations/explore-workflow-ux.md`** — Open-question document; reveals what the maintainers think is uncertain about agent UX (file format for explorations, lifecycle transitions, when to auto-capture). Useful for assumption-extractor as the *negative space* of decided assumptions.
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_DIRECTION.md`** — Embeds product-shaped assumptions: "workspace visibility is not change commitment", linked repos are planning context, agents should explore before proposing. Lines 24-54 and 446-470 are the densest.
- **`OpenSpec/openspec-parallel-merge-plan.md`** — Negative-space assumption document: it explicitly catalogs what the current system *wrongly assumes* (no parallel changes touching same requirement, replace-only semantics suffice). Useful contrast material.
- **`OpenSpec/docs/opsx.md` (lines 460-518)** — "Information Flow" section diagrams the JSON-contract assumption: agents will faithfully run two CLI calls per artifact and parse the response. Strong assumption about agent compliance with multi-step CLI orchestration.

### Pattern-Rich Files

Files that encode reusable cognitive or behavioral patterns.

- **`OpenSpec/src/core/artifact-graph/instruction-loader.ts`** — The `<context>`/`<rules>`/`<template>` injection pattern, the schema-resolution chain, the dependency-info + unlocks pattern. This is the central mechanism the entire OPSX flow rotates around (lines 200-280).
- **`OpenSpec/src/core/artifact-graph/graph.ts`** — Topological sort, ready/blocked computation, `getNextArtifacts(completed)` — the DAG engine pattern.
- **`OpenSpec/src/core/templates/workflows/apply-change.ts`** — The canonical loop pattern: read context → show progress → implement one task → mark `[x]` → repeat. Pause-conditions as a list (lines 75-82) is a reusable pattern.
- **`OpenSpec/src/core/templates/workflows/continue-change.ts`** — "STOP after creating ONE artifact" pattern — explicit single-step rate limiting (lines 67-73). Cf. spec-kit's `[NEEDS CLARIFICATION]` cap pattern.
- **`OpenSpec/src/core/templates/workflows/onboard.ts`** — EXPLAIN → DO → SHOW → PAUSE pattern with phase markers and graceful-exit handling (lines 506-552). Cf. BMAD step-file architecture.
- **`OpenSpec/src/core/templates/workflows/verify-change.ts`** — 3-dimension scorecard pattern (Completeness/Correctness/Coherence × CRITICAL/WARNING/SUGGESTION). Cf. BMAD's parallel review layers, Spec Kit's analyze severity.
- **`OpenSpec/src/core/templates/workflows/propose.ts` and `ff-change.ts`** — The "loop until applyRequires is satisfied" pattern with re-querying status JSON between iterations (lines 65-77 in both).
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts`** — Conflict-detection-then-agentic-resolution pattern (sections 4-5, lines 50-105) and the consolidated status-table pattern (lines 83-106). Conflict-resolution-by-codebase-inspection is a distinctive multi-step reasoning pattern.
- **`OpenSpec/src/core/templates/workflows/sync-specs.ts`** — "Intelligent merging" partial-update pattern (lines 109-115) and per-section delta-application rules (lines 51-72).
- **`OpenSpec/src/core/parsers/requirement-blocks.ts`** — `parseDeltaSpec`, `normalizeRequirementName` — the implementation of the header-as-identifier pattern.
- **`OpenSpec/schemas/spec-driven/schema.yaml`** — The `apply.requires` + `apply.tracks` pattern (lines 148-154), defining what makes a change implementable.
- **`OpenSpec/src/core/legacy-cleanup.ts`** — Detection-then-confirm-then-strip migration pattern (lines 99-160 + 480-510). The "never delete user-authored config files, only marker blocks" rule is a distinctive safety pattern.
- **`OpenSpec/src/core/profiles.ts`** + **`src/core/global-config.ts`** + **`src/core/profile-sync-drift.ts`** — Profile/delivery/workflow filter pattern that controls install footprint.
- **`OpenSpec/src/core/command-generation/adapters/claude.ts`** (and 26 siblings) — The per-tool format-shim pattern. claude.ts is representative; cline.ts is the most divergent (split skills/commands trees).
- **`OpenSpec/openspec/specs/openspec-conventions/spec.md`** — The patterns the framework evangelizes for *user* projects: header-based requirement IDs, RENAMED-FROM-TO handling, archive-process ordering (lines 166-180).
- **`OpenSpec/openspec/changes/workspace-reimplementation-roadmap/README.md`** — The "flat sibling stack with manually-documented order" pattern as a workaround for missing change-stacking metadata. A real-world example of agents living within a framework's gaps.

### Interception-Rich Files

Files containing thinking-interception mechanisms (red flags, guardrails, override-shaped phrases).

- **`OpenSpec/src/core/templates/workflows/explore.ts` (lines 13-18 and 282-289)** — Strongest interception in the framework: "**you must NEVER write code or implement features**". Defines a posture, not a sequence. `Don't implement / Don't fake understanding / Don't rush / Don't force structure / Don't auto-capture / Do visualize / Do explore the codebase / Do question assumptions`. Cf. Claude Code Plan Mode interception.
- **`OpenSpec/src/core/templates/workflows/propose.ts` and `ff-change.ts` (lines 100-108 + 95-108 in command body)** — "**IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file. Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact." Anti-mirror interception specifically targeted at LLM tendency to echo prompt scaffolding.
- **`OpenSpec/src/core/templates/workflows/continue-change.ts` (lines 110-119)** — Single-step rate limit ("Create ONE artifact per invocation … Never skip artifacts or create out of order") and the same anti-mirror "context and rules are constraints for YOU" interception.
- **`OpenSpec/src/core/templates/workflows/archive-change.ts` (lines 25-26 and 108-115)** — Selection interception: "**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose." Repeated verbatim across `verify-change.ts`, `sync-specs.ts`, `bulk-archive-change.ts`. Anti-presumption guardrail.
- **`OpenSpec/src/core/templates/workflows/apply-change.ts` (lines 142-157)** — Pause conditions as interceptions: "Pause if: Task is unclear → ask for clarification / Implementation reveals a design issue → suggest updating artifacts / Error or blocker encountered → report and wait for guidance / User interrupts". Plus "Use contextFiles from CLI output, don't assume specific file names" (anti-fabrication).
- **`OpenSpec/src/core/templates/workflows/verify-change.ts` (lines 147-153)** — False-positive interception: "When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL". Calibration constraint on probability-of-issue claims.
- **`OpenSpec/src/core/templates/workflows/onboard.ts` (lines 122-138 + 555-563)** — Scope guardrail: "If the user picks or describes something too large … For learning the workflow, smaller is better … Let the user override if they insist—this is a soft guardrail." Distinctive *soft*-guardrail pattern. Plus exit-handling interceptions (no-pressure exits, no scope-creep into tutorial).
- **`OpenSpec/src/core/templates/workflows/feedback.ts` (lines 33-95)** — Anonymization + approval interception: "MUST show complete draft before submitting / MUST ask for explicit approval / MUST anonymize sensitive information / DO NOT submit without user confirmation".
- **`OpenSpec/src/core/templates/workflows/sync-specs.ts` (lines 134-139)** — Idempotency interception: "**The operation should be idempotent - running twice should give same result**" — explicit constraint on side-effect predictability.
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts` (lines 236-247)** — 12-line guardrail block at the end ("Allow any number of changes / Always prompt for selection, never auto-select / Detect spec conflicts early / When both changes are implemented, apply specs in chronological order / …"). Densest single-block of interceptions in the framework.
- **`OpenSpec/schemas/spec-driven/schema.yaml`** — `instruction:` fields embed format interceptions: "**CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently." (lines 50-52); "Common pitfall: Using MODIFIED with partial content loses detail at archive time" (line 60).
- **`OpenSpec/openspec/config.yaml`** — Project-level rules are themselves interceptions injected into every artifact request: "Always use path.join() or path.resolve() for file paths - never hardcode slashes / Never assume forward-slash path separators / Tests must use path.join() for expected path values, not hardcoded strings". A live example of how `<rules>` is used as a thought-interception channel.
- **`OpenSpec/src/core/legacy-cleanup.ts` (lines 478-510)** — User-content protection guardrail: "Config files like CLAUDE.md, AGENTS.md are NEVER deleted." Encoded in the cleanup code itself, not just docs.
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_START_HERE.md`** — Continuity-injection interception: "Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history" (line 67). Anti-context-loss guardrail aimed at multi-session agents.
- **`OpenSpec/WORKSPACE_REIMPLEMENTATION_DIRECTION.md`** — "Implementation Discipline" section (lines 416-444): "Build only the next user-visible step. … Avoid starting with internal abstractions unless they are required for the next user-visible capability. Do not start with: Target metadata machinery, Materialization, Adapter abstractions, …". Anti-over-engineering interception aimed at the implementing agent.

## Notes and Caveats

- **Root `AGENTS.md` is intentionally empty (0 bytes).** This is **not** a substantive agent rules file. It is a placeholder so the file exists for the AGENTS.md-compatible tools to find, but the actual agent guidance is delivered via per-tool installed skills/commands. Downstream agents should not read root `AGENTS.md` looking for behavior rules.
- **The legacy `openspec/AGENTS.md` workflow trigger has been removed** as part of the OPSX migration (`src/core/legacy-cleanup.ts:413-422`). The README mentions of `openspec/AGENTS.md` in `README_OLD.md` describe the *prior* design; do not extract from `README_OLD.md` as if it represented the current 1.3.1 system.
- **The "two distinct workflows" question is more nuanced than the task framing implies.** The legacy `/openspec:proposal`, `/openspec:apply`, `/openspec:archive` slash commands no longer have prompt sources in `src/`. Only `legacy-cleanup.ts` knows about them, and only to *delete* their on-disk artifacts during migration. The OPSX workflow (the 11 `openspec-*` skills + `opsx-*` commands) is **the only workflow whose prompt content lives in 1.3.1's source**. `README_OLD.md` documents the legacy workflow for historical/reference purposes; it is no longer authoritative. `docs/migration-guide.md` describes how the legacy workflow is migrated away from.
- **`src/prompts/` is misleading.** Despite the directory name, `src/prompts/searchable-multi-select.ts` is a UI helper for `@inquirer`-style prompts, not agent-facing instructions. The actual agent-facing prompt bodies live in **`src/core/templates/workflows/*.ts`** (12 files including `feedback.ts`). This is the location that downstream extractors should focus on for assumption/pattern/interception extraction. Each `*.ts` file exports two functions: `get<Foo>SkillTemplate()` (the SKILL.md `instructions` body) and `getOpsx<Foo>CommandTemplate()` (the slash command body). The two are *near-identical* in most files (the command form sometimes references `/opsx:<other>` and uses a slightly different "next-step" prompt). Extractors should sample both and dedupe rather than read each file twice in full.
- **`.claude/` and `.claude-plugin/` do not exist in the OpenSpec repo itself.** OpenSpec is the *generator* of these directories in user projects. Claude Code integration is implemented in `src/core/command-generation/adapters/claude.ts` (path: `.claude/commands/opsx/<id>.md`) and skills are emitted via `init.ts` to `.claude/skills/openspec-*/SKILL.md`. There is no `.claude-plugin/marketplace.json` (unlike BMAD).
- **Self-hosting matters for analysis.** `OpenSpec/openspec/` is OpenSpec's own dogfood — 38 capability specs + 17 active changes + an archive of ~80 historical changes. This is **not** a fixture; it is the live working set the OpenSpec team uses on themselves. Specs in `openspec/specs/opsx-*-skill/` and `openspec/specs/specs-sync-skill/` are the *behavioral contracts* the skill prompt files (`src/core/templates/workflows/*.ts`) are supposed to satisfy — useful triangulation for downstream extractors confused about a skill's intent.
- **Workspace support is explicitly under development and unstable.** `docs/concepts.md` warns: "Workspace support is under active development and is not ready for use yet. Do not build external automation, integrations, or long-lived workflows on top of workspace behavior." `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` and `WORKSPACE_REIMPLEMENTATION_START_HERE.md` describe a *planned* multi-repo coordination model that is not yet shipped. Treat workspace material as design-doc rather than encoded-behavior.
- **Known data-loss bug, openly documented.** `openspec-parallel-merge-plan.md` describes a real silent-data-loss failure when two changes touching the same requirement archive in sequence. None of the proposed remediations (fingerprints, `change sync`, scenario-level deltas, structured spec graph) is implemented in 1.3.1. Downstream extractors should treat brownfield-merge claims with appropriate skepticism.
- **The `propose` command (default `core` profile entrypoint) is functionally identical to `ff-change` plus an explicit `openspec new change` step at the start.** They share the same loop body, same TodoWrite usage, same JSON-parsing pattern, and same artifact-creation guidance. Extractors can largely treat them as one pattern instance with two surface forms.
- **OpenSpec is agent-agnostic by design but has 28 entries in `AI_TOOLS`.** Some tools (Forge Code, Kimi CLI, Trae) install only skills, not commands. Some (Codex) install commands to a global path (`$CODEX_HOME/prompts/`) rather than the project. Some (GitHub Copilot) install command files that work only in IDE extensions, not the CLI. These per-tool quirks are encoded in `src/core/command-generation/adapters/*.ts`; extractors interested in cross-tool variation should sample 3-4 adapters (claude, cursor, codex, github-copilot) for the variance.
- **Test suite is structural, not behavioral.** Tests in `test/core/` and `test/commands/` exercise CLI scaffolding (legacy-cleanup, init flows, schema resolution, archive moves) rather than LLM behavior. There is no fixture set of "agent ran skill X and produced output Y" — extractors looking for empirical interception calibration won't find it here.
- **The `feedback` skill is anomalous.** It's the only skill that's installed *unconditionally* (not gated by profile/workflow filter) and the only one that doesn't follow the OPSX `propose/explore/apply/sync/archive` pipeline. It's primarily a privacy/anonymization tool, useful as a contrast case for assumption extraction.
- **Heavy use of duplication between skill and command templates.** Each workflow file in `src/core/templates/workflows/` exports two near-identical bodies (skill instructions vs slash-command content). The duplication is intentional (different invocation contexts) but makes naive line-counting misleading: the framework's effective prompt corpus is roughly half of what a `wc -l src/core/templates/workflows/*.ts` would suggest.
