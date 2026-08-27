# Framework Report: PRD-Taskmaster

## Metadata
- **Name**: PRD-Taskmaster (`prd-taskmaster`)
- **Version**: 3.0.0 (per `install.sh:21` — `VERSION="3.0.0"`. The skill body is titled "PRD Generator for TaskMaster v3.0" in `SKILL.md:19`. The pre-codify file is "v2.0" — `SKILL.md.pre-codify:19`. README v1.0 history block is stale.)
- **Source**: `./prd-taskmaster` (GitHub: `anombyte93/prd-taskmaster`, MIT)
- **Date Analyzed**: 2026-05-07
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

PRD-Taskmaster is a single-skill Claude Code installation that interrogates the user with 12+ structured discovery questions, generates a comprehensive engineer-targeted Product Requirements Document (PRD) from one of two markdown templates, runs 13 deterministic quality checks against the result, and then hands the PRD off to the **Taskmaster MCP/CLI** (an external tool by `eyaltoledano/claude-task-master`) for task generation. It can optionally drive the agent through autonomous task execution in one of four modes (Sequential / Parallel / Full / Manual), with bolted-on runtime utilities for time tracking, git rollback, estimation-accuracy learning, security audit, and crash recovery.

The framing slogan, repeated in `SKILL.md`, the README, and `taskmaster-integration-guide.md`, is **"Planning is 95% of the work."** The framework's stance is that LLM-generated tasks are only as good as the spec they're parsed from, so it invests heavily in the upstream artifact (the PRD) and pushes a strict "PRD before code" gate.

### Theory of Agent Failure

The framework's design implies the agent (and the agent+human pair) fails when:

1. **Specs are vague** — the entire validation engine in `script.py` (lines 95–105, 451–467) is built around a hardcoded `VAGUE_WORDS` list (`fast`, `quick`, `secure`, `scalable`, `performant`, `efficient`, etc.) and a regex penalty (`VAGUE_PATTERN`, up to −5 points) that flags vague language anywhere in the PRD. The validation-checklist (`reference/validation-checklist.md:88–120`) names this as a top-tier failure mode.
2. **Task breakdown happens without ground-truth requirements** — `SKILL.md:38` "Taskmaster Required: Blocks if not detected"; the workflow refuses to proceed without Taskmaster MCP/CLI being installed (`SKILL.md` Step 3, `script.py:cmd_init_taskmaster`). The framework treats freeform task generation as an anti-pattern.
3. **Long-running autonomous work loses its place** — `execution-state.py` (both root `script.py:_SCRIPT_EXECUTION_STATE` and `.taskmaster/scripts/execution-state.py`) tracks `current_task`, `current_subtask`, `mode`, and `last_updated` so a crashed/restarted session can resume; `cmd_preflight` reads this and surfaces "has_crash_state" on entry (`script.py:cmd_preflight`).
4. **Autonomous execution drifts without human checkpoints** — every 5 implementation tasks the framework injects a `USER-TEST-N` task (`script.py:cmd_gen_test_tasks`, `SKILL.md:191–202`) that hard-pauses execution for manual validation. "Stop at next USER-TEST" is a recurring rule across all modes (`SKILL.md.pre-codify:1228–1248`).
5. **Estimates are uncalibrated** — `learn-accuracy.py` (`.taskmaster/scripts/learn-accuracy.py`) tracks estimated-vs-actual time and produces an "adjustment_factor" the agent is supposed to apply to remaining tasks; it explicitly flags >50% variance as outliers.
6. **Implementations skip tests** — the `CLAUDE.md.template` (lines 54–95) hardcodes "MANDATORY: Test-Driven Development" with literal stop-words ("If you catch yourself: writing implementation code before tests → STOP"), and the workflow guide gates "mark task complete" on a `blind-validator` agent run.
7. **Rollbacks are destructive** — `rollback.sh` and the embedded `_SCRIPT_ROLLBACK` create a backup branch before `git reset --hard` to a checkpoint tag; rollback is a first-class user command ("rollback to task X" — `SKILL.md:266`).
8. **Security is left to vibes** — `security-audit.py` greps the codebase for auth/db/api/crypto patterns and auto-emits a per-category checklist before the final user-test checkpoint.
9. **Workflow drift in `CLAUDE.md`** — Step 10.5 explicitly **does not overwrite** an existing `CLAUDE.md` (`SKILL.md:217`); the agent is supposed to preserve user customization.

### Theory of Agent Success

The framework believes agents succeed when:

1. **Mechanics are scripted, judgment is LLMed** — the SKILL.md preamble states it explicitly: *"AI handles judgment (questions, content, decisions); script handles mechanics."* (`SKILL.md:21`). Every deterministic operation (preflight detection, template loading, validation, task-count calc, USER-TEST generation, script generation, backup, progress logging, init) is a `script.py` subcommand returning JSON.
2. **Discovery is exhaustive before generation** — 13 numbered questions in 4 buckets (Essential / Technical / Taskmaster-specific / Open-ended) precede any artifact creation (`SKILL.md:89–115`).
3. **PRDs are graded numerically** — 13 checks → `score`/`max_score` → `EXCELLENT|GOOD|ACCEPTABLE|NEEDS_WORK` (`script.py:cmd_validate_prd`, lines 255–498). Sub-75% triggers a "strongly recommend fixing" message (`SKILL.md:163`).
4. **Tasks are forced into testable atoms** — calculated as `ceil(requirements × 1.5)` clamped to [10, 40] (`script.py:cmd_calc_tasks`), with USER-TEST checkpoints inserted automatically every 5 tasks.
5. **Git checkpoints back every task** — execution mode rules mandate "branch per task (`task-{id}-{slug}`), sub-branch per subtask, merge to main with checkpoint tag" (`SKILL.md:264`). Rollback is parameterized on the resulting `checkpoint-task-NNN` tags.
6. **Time and accuracy data feed back into estimation** — UTC timestamps on every start/complete event (`track-time.py`); after 10 completed tasks, `learn-accuracy.py` proposes an estimate multiplier.
7. **A sibling workflow guide (`CLAUDE.md`) keeps the consuming agent on TDD rails** — TDD-first cycle, blind-validator agent gate, parallelization rules, validation gates, "Always Do / Never Do" checklist (`templates/CLAUDE.md.template:577–602`).

### Prescriptive vs. Advisory

**Strongly prescriptive across the upstream phase, mode-graded prescriptiveness downstream.**

The PRD-generation pipeline is rigid: numbered 12-step workflow, mandatory blocking gate on Taskmaster detection, hardcoded validation rubric, hardcoded vague-word list, deterministic scoring formula, fixed task-count formula, fixed checkpoint cadence (every 5 tasks). The codified `SKILL.md` is itself extremely directive ("AI judgment: …", "Then proceed to Step N").

The execution phase is more advisory and offers a ladder: Sequential ↔ Parallel ↔ Full Autonomous ↔ Manual, with the framework recommending a specific mode based on context ("First-time/critical: Sequential"). Even Full Autonomous explicitly warns it "Skips user validation" (`SKILL.md.pre-codify:818–822`). The TDD `CLAUDE.md.template` is uncompromising in tone ("MANDATORY", "Never Skip Tests", "STOP" if pre-test) but is generated, not enforced — once written, the host agent reads it as advice, not a guardrail.

Compared to peer frameworks: more rigid than OpenSpec (which is "fluid not rigid"), comparable to BMAD in process density but far smaller in surface area, and with a uniquely **codification artifact** (see Key Observations) showing an explicit compression from advisory to prescriptive phrasing.

## Structure

### Directory Layout
```
prd-taskmaster/
├── .git/                                  # (excluded from analysis)
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md                  # Standard bug template (~600 B)
│   │   └── feature_request.md             # Standard feature template (~300 B)
│   └── workflows/
│       └── pr-evidence-contract.yml       # Calls reusable workflow at
│                                          # anombyte93/.github — "PR Evidence Contract".
│                                          # Implies an org-wide PR-evidence policy
│                                          # but the actual contract lives off-repo.
├── .gitignore                             # Ignores .taskmaster/state.json,
│                                          # .taskmaster/tasks/*.json, plus standard
│                                          # macOS/Python/editor artifacts.
│                                          # Also ignores YOUR_NEXT_STEPS.md,
│                                          # PUBLISHING_GUIDE.md, DEVELOPER_README.md,
│                                          # DISCUSSION_WELCOME.md, SHARING_TEMPLATES.md
│                                          # — implying a private "publishing layer".
├── .taskmaster/                           # Self-hosting: framework dogfooded on itself
│   ├── docs/
│   │   └── prd.md                         # Real PRD: "Agentic Arena-Based Skill Creation
│   │                                      # & Optimization System" v4.0 — 36 KB,
│   │                                      # includes 12-section comprehensive PRD output
│   │                                      # (this is the framework's reference example).
│   └── scripts/                           # Concrete instances of the 5 runtime utilities
│       ├── execution-state.py             # Crash-recovery state mgr (88 lines)
│       ├── learn-accuracy.py              # Estimate-vs-actual learner (113 lines)
│       ├── rollback.sh                    # Git checkpoint rollback w/ backup branch
│       ├── security-audit.py              # Codebase pattern scan → checklist
│       └── track-time.py                  # UTC start/complete + duration
│                                          # NOTE: these are the *concrete* versions
│                                          # checked into the repo — the in-skill
│                                          # versions live as embedded strings in
│                                          # `script.py` (`_SCRIPT_*` constants) and
│                                          # may diverge (see Notes & Caveats).
├── CODE_OF_CONDUCT.md                     # ~1.5 KB — Contributor Covenant boilerplate.
├── CONTRIBUTING.md                        # ~1.4 KB — fork, branch, test with real
│                                          # project, PR. No CLA, no test suite mentioned.
├── LICENSE                                # MIT
├── README.md                              # ~19 KB — public-facing pitch + install +
│                                          # usage + FAQ + v2.0 enhancement list.
│                                          # Lags behind SKILL.md (still describes v1.0
│                                          # "8-step workflow" alongside v2.0 features).
├── SKILL.md                               # ~9.6 KB — current codified skill body
│                                          # (v3.0 in title, 12-step workflow, frontmatter
│                                          # `allowed-tools` declares Read/Write/Edit/
│                                          # Grep/Glob/Bash/AskUserQuestion).
├── SKILL.md.pre-codify                    # ~37.5 KB — original v2.0 prose-heavy version,
│                                          # ~4× the size of the codified one. Preserved
│                                          # for diff/diagnostic purposes (see Key
│                                          # Observations: "codification artifact").
├── install.sh                             # ~11 KB — universal installer w/ update check;
│                                          # clones repo to ~/.claude/skills/prd-taskmaster
│                                          # via `git clone --depth 1`. Throttled (24h)
│                                          # GitHub-API release-tag check; writes
│                                          # ~/.config/claude-skills/updates.json cache.
│                                          # Backs up SKILL.md → SKILL.md.bak on upgrade.
├── reference/
│   ├── taskmaster-integration-guide.md    # ~25 KB — agent-facing how-to-write-PRDs
│   │                                      # guide (CRUD/UI/Integration patterns,
│   │                                      # troubleshooting, Taskmaster-ready checklist).
│   └── validation-checklist.md            # ~12 KB — full enumeration of the 13 checks,
│                                      # vague-language patterns, scoring rubric (60-pt
│                                      # max, EXCELLENT/GOOD/ACCEPTABLE/NEEDS_WORK).
├── script.py                              # ~37.7 KB / 1080 lines — THE MECHANICAL
│                                          # ENGINE. 11 subcommands, all emitting JSON.
│                                          # Contains 5 embedded runtime-script templates
│                                          # as triple-quoted Python strings (650+ lines
│                                          # of in-skill scripts).
├── scripts/
│   └── setup-taskmaster.sh                # ~3 KB — *fallback* directory creator for
│                                          # cases where `taskmaster init` is unavailable.
│                                          # Writes a placeholder `.taskmaster/config.json`
│                                          # with `"model": "claude-sonnet-4"`. Note: the
│                                          # main flow uses `script.py init-taskmaster`
│                                          # (which calls real `taskmaster init` via CLI
│                                          # or returns MCP-init params); this file is a
│                                          # legacy/standalone bootstrap.
└── templates/
    ├── CLAUDE.md.template                 # ~14 KB — TDD-first project workflow guide
    │                                      # for the *consuming* project; written into
    │                                      # `./CLAUDE.md` at Step 10.5 with placeholders
    │                                      # `{{PROJECT_NAME}}`, `{{TECH_STACK}}`, etc.
    │                                      # Primary mechanism for context-injecting
    │                                      # TDD discipline, blind-validator usage, agent
    │                                      # usage rules, parallel-task discipline,
    │                                      # commit standards into the host project.
    ├── taskmaster-prd-comprehensive.md    # ~24 KB — full 12-section PRD template
    │                                      # (Executive Summary → Problem → Goals → User
    │                                      # Stories → Functional Reqs → NFRs → Technical
    │                                      # Considerations → Roadmap → Out of Scope →
    │                                      # Open Questions → Validation Checkpoints →
    │                                      # Task Breakdown Hints), with 2FA worked
    │                                      # example throughout.
    └── taskmaster-prd-minimal.md          # ~2 KB — quick template for simple features.
```

### Component Inventory

#### Agent Definitions

PRD-Taskmaster does not define named agent personas in the BMAD/superpowers sense. The skill body in `SKILL.md` is itself the singular "agent definition" (frontmatter `name: prd-taskmaster`, `allowed-tools: [Read, Write, Edit, Grep, Glob, Bash, AskUserQuestion]`). Two implicit agent roles are *referenced* by the generated `CLAUDE.md`:

| File | Name | Purpose |
|------|------|---------|
| `templates/CLAUDE.md.template:181–199` | `blind-validator` | Referenced as `/blind-validator .taskmaster/docs/prd.md` — validates the implementation against the PRD without seeing code. **Not provided by this repo** — assumed present in the host environment. |
| `templates/CLAUDE.md.template:202–248` | `Explore` agent / `general-purpose` agent / `research-squadron` | Referenced as Claude Code Task-tool agents (`/agents:research-squadron …`). Likewise external. |
| `SKILL.md` (frontmatter) | `prd-taskmaster` | The skill itself — Claude Code activates it when the user mentions PRD / product requirements / taskmaster / task-driven development. |

#### Skills / Capabilities

| File | Name | Type | Purpose |
|------|------|------|---------|
| `SKILL.md` | `prd-taskmaster` | Rigid (12 numbered steps, several "Then proceed to Step N" gates) | End-to-end PRD authoring + handoff/execution flow. |
| `SKILL.md.pre-codify` | `prd-taskmaster` (legacy v2.0) | Rigid (13 numbered steps, prose-heavy) | Same flow, more verbose, retained as a codification artifact. |
| `templates/taskmaster-prd-comprehensive.md` | (PRD template) | Rigid scaffold | 12 mandatory PRD sections; the validator's checks (`script.py:cmd_validate_prd`) are calibrated to its headings. |
| `templates/taskmaster-prd-minimal.md` | (PRD template) | Flexible scaffold | Smaller "Problem & Solution / Requirements / Technical Notes / Implementation / Out of Scope / Open Questions" structure. |
| `templates/CLAUDE.md.template` | (TDD workflow guide) | Process (TDD cycle, agent-usage rules, parallel rules, "Always Do / Never Do") | Injected into the host project's root as `CLAUDE.md` to govern all subsequent agent work. |
| `reference/taskmaster-integration-guide.md` | (Best-practices reference) | Advisory | How to write Taskmaster-ready PRDs; called out by the troubleshooting docs but not loaded automatically in the skill flow. |
| `reference/validation-checklist.md` | (Validation rubric) | Advisory + canonical | The human-readable counterpart to `script.py:cmd_validate_prd`. Section 11 ("Manual Validation Checklist") is intended for human review beyond the automated 13 checks. |

#### Orchestration Mechanisms

| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| `script.py preflight` | CLI subcommand emitting JSON | Step 1 of `SKILL.md` | Scans environment for `.taskmaster/`, PRD path, task counts, taskmaster MCP/CLI presence, host `CLAUDE.md`, and crash state. Single source of truth for routing. |
| `script.py detect-taskmaster` | CLI subcommand | Step 3 (re-check after install) | MCP-config probe + `which taskmaster` + `taskmaster --version`. Hard gate — workflow refuses to proceed if "none". |
| Crash-recovery resume | State machine | Preflight → if `has_crash_state` true | Reads `.taskmaster/state/execution-state.json`; presents user with 4-option resume menu (continue subtask / restart task / last checkpoint / start fresh). |
| Existing-PRD detector | Conditional branch | Step 2 | Routes the agent to one of {execute / update / replace / review} via AskUserQuestion. |
| `script.py validate-prd` | Validation engine | Step 7 | 13 checks across 3 categories (required-elements, taskmaster-specific, vague-language penalty); returns score, grade, warnings. |
| `script.py calc-tasks` | Pure computation | Step 8 | `ceil(requirements × 1.5)`, clamped [10, 40]. Determines `numTasks` for Taskmaster's `parse-prd`. |
| `script.py gen-test-tasks` | Generator | Step 9 | Inserts `USER-TEST-N` tasks every 5 implementation tasks; returns title, description, dependencies, full markdown checklist template. |
| `script.py gen-scripts` | Generator | Step 10 | Materializes 5 runtime utilities into `.taskmaster/scripts/` (track-time, rollback, learn-accuracy, security-audit, execution-state). |
| `script.py init-taskmaster --method {cli\|mcp}` | CLI invoker / MCP-params returner | Step 5 | For CLI: shells out to `taskmaster init --yes --store-tasks-in-git --rules=claude`. For MCP: returns the params the agent must pass to `mcp__task-master-ai__initialize_project`. |
| `script.py backup-prd` | File operation | Existing-PRD "replace" branch | Timestamped copy: `prd-backup-YYYYMMDD-HHMMSS.md`. |
| `script.py log-progress` | File appender | After every task completion (in execution modes) | Appends task entry to `.taskmaster/docs/progress.md`. |
| `track-time.py start\|complete <task> [subtask]` | Stopwatch | All execution modes | Per-task and per-subtask UTC timestamps in `.taskmaster/state/`. |
| `execution-state.py status\|start\|complete\|checkpoint` | State updater | All execution modes + crash detection | Persists `current_task`, `current_subtask`, `mode`, `last_updated`, `completed_tasks`. |
| `learn-accuracy.py` | Estimator-feedback | Triggered after every 10 tasks at USER-TESTs (per `SKILL.md.pre-codify:1057`) | Computes adjustment factor; recommends scaling future estimates. |
| `security-audit.py` | Pattern scanner | Before the final USER-TEST | Greps codebase for auth/db/api/crypto/upload/env patterns; emits per-category checklist. |
| `rollback.sh <task_num>` | Git operation | User says "rollback to task X" | Backs up current state to `rollback-backup-<ts>` branch, then `git reset --hard checkpoint-task-NNN`, appends note to progress.md. |
| Step-10.5 `CLAUDE.md` injection | One-shot context-injection | After PRD validation, before handoff | Writes the TDD workflow guide into the project root if not present. Optionally writes `codex.md` for Codex users. |
| `install.sh` | Installer + updater | User-invoked / curl-piped | Clones repo to `~/.claude/skills/prd-taskmaster`, copies SKILL.md / script.py / templates / reference / install.sh, writes `.version` file, runs throttled GitHub-API update check. |
| `setup-taskmaster.sh` | Legacy bootstrap | Manual fallback only | Creates `.taskmaster/{docs,tasks,reports}` and a placeholder `.taskmaster/config.json`. Not in the v3.0 flow. |
| `pr-evidence-contract.yml` | CI workflow | PR opened/edited/synchronized/reopened/ready-for-review on this repo | Calls reusable workflow `anombyte93/.github/.github/workflows/pr-evidence-contract.yml@main`. The actual contract is off-repo. |

#### Configuration / Manifests

| File | Purpose |
|------|---------|
| `SKILL.md` (YAML frontmatter, lines 1–17) | Skill name, description, `allowed-tools` whitelist. The description is the activation prompt. |
| `install.sh` (top constants) | `REPO_OWNER=anombyte93`, `REPO_NAME=prd-taskmaster`, `SKILL_NAME=prd-taskmaster`, `VERSION=3.0.0`, `SKILL_DIR=$HOME/.claude/skills/prd-taskmaster`. |
| `.gitignore` | Standard ignores + 5 private docs (YOUR_NEXT_STEPS.md, PUBLISHING_GUIDE.md, DEVELOPER_README.md, DISCUSSION_WELCOME.md, SHARING_TEMPLATES.md) — implies a private development pipeline external to the public repo. |
| `~/.claude/skills/prd-taskmaster/.version` (written by `install.sh`) | Records `${VERSION}`, install timestamp, mode (install/upgrade), repo. |
| `~/.config/claude-skills/updates.json` (written by `install.sh`) | Per-skill `last_check` / `latest` / `current` cache, throttled to once per 24h. |
| `.taskmaster/config.json` (written by legacy `setup-taskmaster.sh` only) | Placeholder Taskmaster config with `"model": "claude-sonnet-4"`. |

#### Platform Adapters

| Platform | Files | Notes |
|----------|-------|-------|
| Claude Code (primary) | `SKILL.md`, `install.sh` (clones to `~/.claude/skills/prd-taskmaster`), `templates/CLAUDE.md.template` (writes `./CLAUDE.md`) | The default and best-supported target. `install.sh` hardcodes `~/.claude/skills/`. |
| Codex (declared "Untested") | `README.md:77–119`, `templates/CLAUDE.md.template:27–48` (cp CLAUDE.md → codex.md instructions), `SKILL.md:228` | The skill asks the user (via AskUserQuestion) whether they're using Codex; if yes, an identical `codex.md` is written. |
| Taskmaster MCP (preferred) | `script.py:_detect_taskmaster_method` (probes `~/.claude/settings/mcp.json`, `~/.config/claude-code/mcp.json`, `.mcp.json`) | The skill orchestrates `mcp__task-master-ai__initialize_project`, `mcp__task-master-ai__parse_prd`, `mcp__task-master-ai__expand_all`, `mcp__task-master-ai__add_task` via instructions to the AI; the script itself only returns parameter dicts. |
| Taskmaster CLI (fallback) | `script.py:cmd_init_taskmaster`, `SKILL.md:184–187` | Direct shell-out to `taskmaster init/parse-prd/expand-all/add-task`. |

## Key Observations

### Instruction Priority Scheme

Implicit, not formally declared. The codified `SKILL.md` consistently uses imperative voice ("**If `none`**: Block and show installation instructions", "**No proceeding without taskmaster detected**", "Then proceed to Step 2") and treats the script outputs as ground truth (`Use preflight JSON: …`). Conflict resolution is biased toward the script's view of state — e.g. the existing-PRD detector is explicit that `script.py preflight` outputs determine the routing, not the agent's recollection or the user's claim.

The host project's `CLAUDE.md` template, once installed, claims authority by declaring TDD "MANDATORY" and listing "Always Do / Never Do" rules — but these are advisory in the sense that the skill cannot enforce them after the host agent takes over.

### Context Management

PRD-Taskmaster's strategy is **deferred + JSON-marshaled**:

- Heavy artifacts (the two PRD templates, the `CLAUDE.md.template`) are loaded only when needed via `script.py load-template` or `Read`, not preloaded into the agent's prompt.
- Every deterministic operation returns JSON, so the agent's context cost is bounded by the response shape rather than by reading raw files.
- The 5 runtime utilities are not stored in the skill at install time — they are *embedded* as Python triple-quoted strings inside `script.py` (`_SCRIPT_TRACK_TIME`, `_SCRIPT_ROLLBACK`, `_SCRIPT_LEARN_ACCURACY`, `_SCRIPT_SECURITY_AUDIT`, `_SCRIPT_EXECUTION_STATE`) and only materialized into the host project at Step 10.
- The `CLAUDE.md` injection is the **primary persistent context-injection** mechanism: it writes ~14 KB of TDD/agent-usage/quality-gate guidance into the host project once, after which Claude Code reads it on every session.

### Quality Assurance Model

Three-layer:

1. **Pre-PRD discovery**: 13 questions in 4 buckets force structured input.
2. **Post-PRD validation**: 13 deterministic checks (`script.py:cmd_validate_prd`) covering Required Elements (×9 @ 5 pts), Taskmaster-specific (×4 @ 3 pts), and a vague-language penalty (up to −5). Grade thresholds at 91/83/75% map to EXCELLENT / GOOD / ACCEPTABLE / NEEDS_WORK. Notable: `passed: stories_ok or not ac_counts` (line 335) deliberately *passes* the user-stories check if no stories are found, accommodating the minimal template.
3. **Post-implementation validation**: `USER-TEST-N` tasks every 5 tasks force human checks; the host `CLAUDE.md` mandates a `blind-validator` agent run before "task complete"; `security-audit.py` runs before the final USER-TEST; `learn-accuracy.py` runs after every 10 tasks.

### Multi-Agent Architecture

Single primary agent (the skill) orchestrating an external task system:

- The skill itself drives Claude Code's main agent.
- Taskmaster MCP/CLI is an external orchestrator the skill *delegates to* for task generation/expansion (`parse_prd`, `expand_all`, `add_task`).
- `templates/CLAUDE.md.template` references three Claude Code agent types (`blind-validator`, `Explore`, `general-purpose`) and one slash command (`/agents:research-squadron`) — these are assumed to exist in the host environment but are NOT bundled with this repo.

This is more of a **wrapper-over-Taskmaster** architecture than a multi-agent framework.

## Areas for Deep Analysis

### Assumption-Rich Files

- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` — Densest assumption surface: hardcoded `numTasks` formula, fixed checkpoint cadence (every 5 tasks), 4-tier autonomy ladder with mode-recommendation heuristics ("First-time/critical: Sequential"), assumes Claude Code provides `AskUserQuestion`/`Read`/`Glob`/`Bash`, and assumes Taskmaster is the canonical task-breakdown layer. Look for: model-tier assumptions, user-engagement assumptions, what counts as "a typical PRD".
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/script.py` (lines 95–105 and 255–498) — Encodes a specific theory of "what makes a PRD good": SMART metrics, REQ-NNN numbering, Must/Should/Could prioritization, vague-word ban list. The grading thresholds (91/83/75) are uncalibrated magic numbers. Check `cmd_calc_tasks` (501–512) for the requirements→tasks ratio assumption.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/templates/CLAUDE.md.template` — Highly opinionated about the host workflow: TDD-first ("MANDATORY", "Tests are 95% of planning"), parallel-tool-call rules ("Always parallelize when possible"), agent-vs-direct-tool decision rules, and a `blind-validator` gate that assumes such an agent exists. Embeds claims about LLM behavior (e.g. "Trust agent output - agents are specialized, their results are reliable").
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/templates/taskmaster-prd-comprehensive.md` — Encodes the "right" PRD structure: 12 sections, P0/P1/P2 priority, validation checkpoints per phase, ~119h sample budget. Look for default architecture-stack assumptions (PostgreSQL, Redis, Kubernetes, JWT, bcrypt cost 12 — used as exemplars, but they leak into outputs).
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/reference/taskmaster-integration-guide.md` — Assumes a specific task-sizing taxonomy (Small 2–4h / Medium 4–8h / Large 8–16h / "Extra Large 16+ should be broken down — taskmaster will struggle"), an explicit theory of what taskmaster fails at, and prescribes one specific PRD-→-task formula.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/reference/validation-checklist.md` — The "manual validation" section (lines 213–286) embeds assumptions about which stakeholders must sign off (Engineering / Product / Design / QA / Support).
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/.taskmaster/scripts/learn-accuracy.py` — Embeds the assumption that human/agent estimation drift is recoverable via a single multiplicative `adjustment_factor`, and that 3+ tasks suffice for analysis.

### Pattern-Rich Files

- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` — Codified workflow patterns: pipeline (12 steps), pre-flight detection, branch-per-task git discipline, USER-TEST checkpoint cadence, fan-out (4 modes from one decision point), AI-judgment / script-mechanics separation.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md.pre-codify` — Same patterns in prose form; useful for diff against the codified version to see what was kept, dropped, or restructured during codification.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/script.py` (lines 33–164, 565–598) — `cmd_preflight` is a textbook "context injection at session start" pattern; `cmd_gen_scripts` is "materialize on demand" instead of bundling files at install time.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/templates/CLAUDE.md.template` (lines 52–95, 260–318, 321–371) — TDD cycle (RED → GREEN → REFACTOR → VALIDATE), parallel-task discipline, blind-validator gate as quality checkpoint, "use agents to reduce main context consumption" pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/.taskmaster/scripts/track-time.py` + `.taskmaster/scripts/learn-accuracy.py` — Combined: an iterative-refinement loop where actuals feed estimate adjustments. This is a *self-calibrating* pattern.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/reference/taskmaster-integration-guide.md` (lines 348–504) — Three named PRD patterns (CRUD API, UI Component, Integration Feature) with prescribed task structures.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/.taskmaster/scripts/execution-state.py` and `script.py:_SCRIPT_EXECUTION_STATE` — Persistent state-machine pattern for crash recovery; explicit `current_task` / `current_subtask` granularity reflects a theory of where execution can fail.

### Interception-Rich Files

- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` — Behavioral guardrails: "**No proceeding without taskmaster detected**" (Step 3), "Pre-check: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip." (Step 10.5), "If grade is NEEDS_WORK, strongly recommend fixing before proceeding" (Step 7). Priority overrides: explicit hard-stops between steps.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/script.py` (lines 95–105, 451–467) — Vague-word interception: a hardcoded list of 16 "fail-the-spec" words (`fast`, `quick`, `slow`, `good`, `bad`, `poor`, `user-friendly`, `easy`, `simple`, `secure`, `safe`, `scalable`, `flexible`, `performant`, `efficient`) plus a "should be" / "must be" / "needs to be" qualifier — caught by regex even without surrounding numbers.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/templates/CLAUDE.md.template` (lines 88–95, 591–602) — Strong thought-interception language: "If you catch yourself: Writing implementation code before tests → STOP / Skipping tests 'to move faster' → STOP / Planning to 'add tests later' → STOP. Always write tests first." "Never Do" list: 8 prohibited behaviors including "Mark task complete without validation", "Force push to main/master".
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md.pre-codify` (lines 1228–1248) — The autonomous-execution rules contain a layered set of fail-soft rules: "If task fails tests: retry once, then log and skip / If dependency missing: log and skip" — interception against runaway error cascades.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/.taskmaster/scripts/security-audit.py` — Security countermeasures: pattern-scan-driven checklist generation. Note: this targets *defensive output* (telling the human reviewer what to check), not blocking the agent itself — a borderline case for the security-countermeasure interception type.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/.taskmaster/scripts/rollback.sh` — Failure-mode countermeasure: backup branch creation before destructive `git reset --hard`; explicit interactive `yes/no` confirmation gate.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/reference/validation-checklist.md` (lines 88–162) — Vague-language and missing-detail warnings as a categorized interception system; serves as the *human-readable* counterpart to the regex-based interceptor in `script.py`.
- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` Step 11 (Mode recommendation block) — Attention director: "AI judgment: Recommend mode based on context: First-time/critical: Sequential …" forces the agent to surface a specific recommendation rather than letting the user pick blind.

### Codification Artifact (special interest)

The pair `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` (~9.6 KB, v3.0) and `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md.pre-codify` (~37.5 KB, v2.0) reflects an **explicit codification/compression event** in the framework's history. Differences worth a focused diff in Phase 2:

- The pre-codify version embeds full bash output examples, full per-mode execution-prompt templates, full "if user says X, respond with Y" dialogue scripts, and full script-implementation walkthroughs.
- The codified version pushes all mechanics into `script.py` and reduces the SKILL body to "call this command, then proceed to Step N". Stylistic norms compressed: emojis dropped, "**CRITICAL**" / "**FIRST ACTION**" emphasis stripped, dialog templates removed.
- What was preserved: the 12 numbered steps, the 13 discovery questions, the 4 execution modes, the every-5-tasks USER-TEST cadence, the existing-PRD branch logic, the gating "no proceeding without taskmaster".
- What was dropped: full execution-prompt templates (now referred to but not inlined), full output formatting examples, most "claude says / user says" dialog scaffolding.
- What was added/restructured: explicit "Script location" and "All script commands output JSON" preamble; the AI-judgment / script-mechanics separation principle stated as the skill's *raison d'être*.

This is itself a meta-level design choice: the framework's authors moved from **persuasion-based + prose-as-instruction** to **structure-based + script-as-source-of-truth**. Phase 2 should record this as a deliberate move along the compliance-theory spectrum.

### Wrap-Around Artifact

- `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/SKILL.md` Step 5 + `/Users/chadyuk/Dropbox/Code/meta-think/prd-taskmaster/script.py:cmd_init_taskmaster` — The framework wraps Taskmaster MCP/CLI rather than reimplementing it. The wrapper adds: PRD validation (Taskmaster has none of comparable rigor), USER-TEST checkpoint insertion, datetime tracking, accuracy learning, security audit, crash recovery, rollback. Note for Phase 2: assess the *delta* — what does PRD-Taskmaster believe Taskmaster fails to provide?

## Notes and Caveats

- **Two execution-state implementations**: `.taskmaster/scripts/execution-state.py` (the version checked into the dogfood project) is class-based and has a different schema from `_SCRIPT_EXECUTION_STATE` embedded in `script.py` (procedural, slightly different field names: `last_updated` vs `last_update`, `completed_tasks` field handling). Phase 2 should treat the embedded version as the *authoritative* one — it's what gets installed into new host projects. The `.taskmaster/` files are the framework's self-application from a previous version.
- **Two security-audit implementations**: same divergence — the embedded `_SCRIPT_SECURITY_AUDIT` (categories: authentication, database, api, encryption, file_upload, environment) differs from `.taskmaster/scripts/security-audit.py` (categories: Authentication, OAuth, Database, Input Validation). The embedded version is canonical; the dogfood version is older.
- **README staleness**: `README.md` documents an "8-step workflow" (line 357), v1.0 history block (line 566), and a "Known Limitations" section that predates v3.0; it co-exists with a "What's New in v2.0" section (line 578). The codified `SKILL.md` is the authoritative spec.
- **Stale `script.py.bak` not present**: no backup of script.py was found despite SKILL.md being backed up by `install.sh`. Treat the live `script.py` as the only source.
- **`PUBLIC_README.md` referenced but not present**: README.md (line 426) references a `PUBLIC_README.md` in the file structure, but it doesn't exist in the repo. Likely a documentation drift artifact.
- **Off-repo dependencies**: `pr-evidence-contract.yml` calls `anombyte93/.github`, `templates/CLAUDE.md.template` references `/blind-validator` and `/agents:research-squadron` (not provided here), and `script.py:cmd_init_taskmaster` MCP path requires `mcp__task-master-ai__*` tools provided by an external MCP server. The framework's full behavior cannot be reproduced from this repo alone.
- **Self-hosting evidence**: `.taskmaster/docs/prd.md` is the framework's own dogfood — a 36 KB v4.0 PRD for an *unrelated* project ("Agentic Arena-Based Skill Creation & Optimization System"). It's a good worked example of what comprehensive-template output looks like in practice; useful as a reference for Phase 2 pattern extraction even though it describes a different system.
- **Codex support is disclosed as untested**: `README.md:77` — Phase 2 should not over-weight Codex-specific patterns; they are aspirational.
- **The `prompts/` and `agents/` directories typical of multi-agent frameworks are absent**: PRD-Taskmaster is a single-skill, single-agent framework with strong process scaffolding around task-breakdown delegation.
