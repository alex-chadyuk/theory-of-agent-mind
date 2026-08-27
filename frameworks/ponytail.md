# Framework Report: Ponytail

## Metadata
- **Name**: Ponytail ("lazy senior dev mode")
- **Version**: 4.5.0 (declared in all four plugin/extension manifests: `.claude-plugin/plugin.json:3`, `.codex-plugin/plugin.json:3`, `.github/plugin/plugin.json:4`, `gemini-extension.json:3`)
- **Source**: /Users/chadyuk/Dropbox/Code/meta-think/ponytail (local checkout; upstream github.com/DietrichGebert/ponytail)
- **Date Analyzed**: 2026-06-15
- **Analyzer**: framework-analyzer agent

### Version discrepancy (must-surface)
The four host manifests declare **4.5.0**, but `package.json:3` declares **0.1.0**. `package.json` is the pi-package / npm descriptor (`keywords: ["pi-package", "pi", "skills"]`) and appears to carry an unmaintained version field; the plugin manifests are the user-facing release version. The benchmark history (`benchmarks/results/`) speaks in its own internal lineage — `v1 → v2 → v3` (prose/latency iterations in `2026-06-12-caveman-vs-ponytail.md`) and a separate **"v4 hardening"** (`2026-06-12-v4-hardening-vs-caveman.md`) — which does **not** map cleanly to either manifest number. Treat 4.5.0 as the release version; the package.json=0.1.0 and the benchmark "v1–v4" lineage are independent numbering schemes, not the same axis.

## Purpose and Philosophy

Ponytail is a **behavioral-constraint / persona framework** that forces a coding agent toward the simplest, shortest solution that actually works. It is not an SDLC orchestrator: it adds no phases, gates, or workflow stages. Instead it injects a single persona ("a lazy senior developer — lazy means efficient, not careless; the best code is the code never written") plus a six-rung decision ladder (YAGNI → stdlib → native platform → installed dependency → one line → minimum that works) that the agent applies *before writing any code*. Its entire purpose is to **reduce output** — the opposite design intent of the workflow frameworks already in the KB, which add structure to *expand* and *sequence* agent activity.

The framework's tagline ("He says nothing. He writes one line. It works.") and FAQ ("Does it scale? The code you never wrote scales infinitely") signal an explicit philosophical stance: complexity is the default failure mode of an LLM coding agent, and the highest-value intervention is suppression, not elaboration.

### Theory of Agent Failure
Ponytail believes the default coding agent **over-builds**: it installs dependencies for problems the platform already solves (the canonical `flatpickr` vs `<input type="date">` example in `examples/date-picker.md`), reinvents the standard library, scaffolds speculative abstractions (interfaces with one implementation, factories with one product, config for values that never change), and writes 120-line infrastructure classes for unmeasured problems (`examples/caching.md`). A second, subtler failure the framework targets empirically (visible in `benchmarks/results/2026-06-12-caveman-vs-ponytail.md` v1→v2): even when an agent writes minimal *code*, it then **smuggles complexity back as prose** — long "here's what I skipped and why" essays — and **deliberates too long** about what not to build (v1 was slower than the caveman baseline because "ponytail deliberated about what not to build"). The framework also fears **over-correction**: a constrained agent that simplifies away security, validation, data-loss handling, accessibility, hardware calibration, or that drops the one runnable check.

### Theory of Agent Success
Effective agents apply elimination as a **reflex, not a research project** (`skills/ponytail/SKILL.md:39-40`: "The ladder is a reflex, not a research project. Two rungs work → take the higher one and move on."). Success is: stop at the first ladder rung that holds, ship the lazy version immediately and *question the requirement in the same response* rather than stalling ("Never stall on an answer you can default", `SKILL.md:48`), output code-first with at most three short lines of justification, and mark every deliberate shortcut with a `ponytail:` comment that names its ceiling and upgrade path so the simplification reads as intent rather than ignorance and stays auditable later. Success is measured concretely: fewer lines, fewer dependencies, fewer files, lower token cost, lower latency, while still passing correctness and safety probes.

### Prescriptive vs. Advisory
**Prescriptive at the level of a single rule, advisory at the level of any one decision.** The ladder is a rigid, ordered procedure ("stop at the first rung that holds") and the persistence clause is absolute ("ACTIVE EVERY RESPONSE. No drift back to over-building. Still active if unsure", `SKILL.md:25-26`). But it is not workflow-prescriptive — it dictates no sequence of tasks, no artifacts, no review stages the agent must produce. The intensity ladder (lite/full/ultra) lets the user dial *how* aggressively the constraint binds. The "When NOT to be lazy" carve-out (`SKILL.md:76-92`) and "User insists → build it, no re-arguing" make it advisory at the boundary. Net: a prescriptive *constraint* layered onto an otherwise unconstrained agent, the inverse of a prescriptive *process*.

## Structure

### Directory Layout
```
ponytail/
├── package.json                      # pi-package descriptor (version 0.1.0) + npm test script
├── opencode.json                     # OpenCode plugin pointer
├── gemini-extension.json             # Gemini CLI extension manifest (v4.5.0, contextFileName→AGENTS.md)
├── AGENTS.md                         # compact canonical ruleset (drift-guard source)
├── README.md                         # marketing + install + FAQ + benchmark headline
├── LICENSE                           # MIT
├── .env.example                      # ANTHROPIC_API_KEY for benchmarks
├── .gitignore
├── .claude-plugin/
│   ├── plugin.json                   # Claude Code manifest (v4.5.0)
│   └── marketplace.json              # Claude Code marketplace entry
├── .codex-plugin/plugin.json         # Codex manifest (v4.5.0)
├── .github/
│   ├── copilot-instructions.md       # Copilot editor thin copy
│   ├── plugin/plugin.json            # Copilot CLI manifest (v4.5.0)
│   ├── plugin/marketplace.json       # Copilot CLI marketplace entry
│   ├── workflows/test.yml            # CI: rule-copy check + npm test
│   └── FUNDING.yml
├── .agents/plugins/marketplace.json  # Antigravity marketplace entry
├── .cursor/rules/ponytail.mdc        # Cursor thin copy (alwaysApply)
├── .windsurf/rules/ponytail.md       # Windsurf thin copy
├── .clinerules/ponytail.md           # Cline thin copy
├── .kiro/steering/ponytail.md        # Kiro thin copy (inclusion: always)
├── .opencode/
│   ├── command/{ponytail,-review,-audit,-debt}.md   # OpenCode slash commands
│   └── plugins/ponytail.mjs          # OpenCode server plugin (per-turn injection)
├── commands/{ponytail,-review,-audit,-debt}.toml    # Claude/Codex/Gemini slash commands
├── docs/agent-portability.md         # the 13-host adapter table
├── skills/
│   ├── ponytail/SKILL.md             # RUNTIME SOURCE OF TRUTH — the ladder, rules, intensity
│   ├── ponytail-review/SKILL.md      # over-engineering review of a diff
│   ├── ponytail-audit/SKILL.md       # whole-repo over-engineering audit
│   ├── ponytail-debt/SKILL.md        # harvest ponytail: comments into a debt ledger
│   └── ponytail-help/SKILL.md        # reference card
├── hooks/
│   ├── hooks.json                    # Claude Code SessionStart + UserPromptSubmit
│   ├── copilot-hooks.json            # Copilot CLI sessionStart + userPromptSubmitted
│   ├── ponytail-activate.js          # SessionStart: write flag, inject filtered ruleset
│   ├── ponytail-mode-tracker.js      # UserPromptSubmit: parse /ponytail commands
│   ├── ponytail-config.js            # mode resolution: env > config file > 'full'
│   ├── ponytail-instructions.js      # shared instruction builder + mode filter + fallback
│   ├── ponytail-runtime.js           # flag-file state, per-host output shaping (Codex/Copilot)
│   ├── ponytail-statusline.sh        # [PONYTAIL] / [PONYTAIL:ULTRA] badge (bash)
│   └── ponytail-statusline.ps1       # same badge (PowerShell)
├── pi-extension/
│   ├── index.js                      # pi extension: per-turn injection + command registration
│   ├── package.json                  # private dev descriptor
│   └── test/{extension,helpers}.test.js
├── scripts/check-rule-copies.js      # DRIFT GUARD: byte-compares copies + 5 rule invariants
├── benchmarks/
│   ├── README.md                     # method + median results table
│   ├── promptfooconfig.yaml          # 3 arms × 3 models × 5 tasks, loc + correctness gates
│   ├── behavior.yaml                 # 3 behavior gates (hardware/explanation/onecheck)
│   ├── behavior.js                   # heuristic graders for the 3 gates
│   ├── correctness.js                # per-task functional execution gate
│   ├── loc.js                        # deterministic LOC measurement (always passes)
│   ├── prompts.json                  # task definitions for subagent harness
│   ├── benchmark-local.py            # Ollama-based local-model runner
│   ├── arms/{baseline,caveman,ponytail}.js  # prompt arms
│   ├── arms/caveman-SKILL.md         # vendored competing skill
│   └── results/*.md                  # 3 empirical writeups (v1-v3, v4-hardening, llama3.2)
├── examples/                         # 5 before/after vignettes
│   └── {api-endpoint,caching,date-picker,email-validation,sorting}.md
├── tests/*.test.js                   # 8 node:test files (hooks, plugins, graders)
└── assets/                           # logos, benchmark SVG
```

### Component Inventory

#### Agent Definitions
| File | Name | Purpose |
|------|------|---------|
| — | — | **No multi-agent / persona sub-agent architecture exists.** Ponytail is single-agent, in-context constraint injection. There are no `agents/` definitions, no orchestrated personas, no delegation. The behavioral "definition" of the agent is carried entirely by the SKILL.md files (classified under Skills below) and the always-on ruleset. The benchmark harness (`benchmarks/prompts.json`) does spawn "one fresh subagent per task," but that is an evaluation rig, not a runtime orchestration mechanism. |

#### Skills / Capabilities
| File | Name | Type (Rigid/Flexible/Process) | Purpose |
|------|------|------|---------|
| skills/ponytail/SKILL.md | ponytail | Process + Rigid ladder | The core behavioral mode. Carries the ordered 6-rung ladder (lines 31-37), the rules (44-50), output cap (53-61), intensity table (64-74), and the "When NOT to be lazy" guardrails (76-92). Persistent ("ACTIVE EVERY RESPONSE"). This is the runtime source of truth. |
| skills/ponytail-review/SKILL.md | ponytail-review | Process (one-shot report) | Reviews a *diff* for over-engineering only. Tagged findings (`delete:`/`stdlib:`/`native:`/`yagni:`/`shrink:`), one line each, ends with `net: -<N> lines possible.` Lists, never applies. |
| skills/ponytail-audit/SKILL.md | ponytail-audit | Process (one-shot report) | Same as review but whole-repo, ranked biggest-cut-first; ends with `net: -<N> lines, -<M> deps possible.` |
| skills/ponytail-debt/SKILL.md | ponytail-debt | Process (one-shot report) | Greps the repo for `ponytail:` comment markers and builds a debt ledger (file:line, ceiling, upgrade trigger); flags `no-trigger` shortcuts that "silently rot." Optionally persists to `PONYTAIL-DEBT.md`. |
| skills/ponytail-help/SKILL.md | ponytail-help | Reference | Static quick-reference card for levels, skills, commands, default-mode config. Explicitly one-shot, "do NOT change mode, write flag files, or persist anything." |

#### Orchestration Mechanisms
| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| ponytail-activate.js | SessionStart hook | session start/resume/clear/compact (`hooks/hooks.json:5`) | Writes the `.ponytail-active` flag at the resolved mode, then injects the SKILL.md ruleset *filtered to the active intensity* as hidden SessionStart context. Also nudges Claude to set up the statusline if unconfigured. |
| ponytail-mode-tracker.js | UserPromptSubmit hook | every user prompt (`hooks/hooks.json:17`) | Parses the prompt for `/ponytail[-review]` commands (and `@`/`$` variants), updates the flag file, and emits "PONYTAIL MODE CHANGED" context. Also detects "stop ponytail" / "normal mode" to clear. |
| Per-turn system-prompt injection (OpenCode) | Server-plugin hook | every chat turn (`.opencode/plugins/ponytail.mjs:47` `experimental.chat.system.transform`) | Appends `getPonytailInstructions(mode)` to the system prompt each turn; `command.execute.before` persists `/ponytail` switches to a flag file beside opencode config. |
| Per-turn system-prompt injection (pi) | Extension hook | every agent start (`pi-extension/index.js:147` `before_agent_start`) | Appends the instructions to the system prompt unless mode is off; `session_start` resolves mode from session entries; `input` listener catches "stop ponytail". |
| Flag-file mode state machine | Persisted state | written by hooks/plugins | `.ponytail-active` holds the current intensity. Location is host-specific (`~/.claude/`, `$PLUGIN_DATA` for Codex, `$COPILOT_PLUGIN_DATA` for Copilot, opencode config dir). Read by the statusline scripts. |
| Statusline badge | Display | Claude Code statusline command | `ponytail-statusline.sh`/`.ps1` read the flag file and print `[PONYTAIL]` or `[PONYTAIL:ULTRA]`. Activation hook proactively offers to wire this into settings.json. |

Note: the two hooks are duplicated per full-plugin host (Claude `hooks.json` vs Copilot `copilot-hooks.json`), with host-specific env-var expansion (`${CLAUDE_PLUGIN_ROOT}` vs `${PLUGIN_ROOT}`, and PowerShell `$env:` variants guarded by `tests/hooks-windows.test.js`).

#### Configuration / Manifests
| File | Purpose |
|------|---------|
| .claude-plugin/plugin.json | Claude Code plugin manifest, v4.5.0, capabilities Instructions + Lifecycle hooks. |
| .codex-plugin/plugin.json | Codex plugin manifest, v4.5.0, points at `skills/`, `commands/`, `hooks/`. |
| .github/plugin/plugin.json | Copilot CLI plugin manifest, v4.5.0, hooks→`hooks/copilot-hooks.json`. |
| gemini-extension.json | Gemini CLI extension, v4.5.0, `contextFileName: AGENTS.md` (always-on context). |
| opencode.json | OpenCode pointer to `.opencode/plugins/ponytail.mjs`. |
| package.json | pi-package/npm descriptor, **v0.1.0** (discrepancy), `pi.extensions`+`pi.skills`, test script. |
| {.claude-plugin,.github/plugin,.agents/plugins}/marketplace.json | Marketplace listings for Claude/Copilot/Antigravity installation. |
| ponytail-config.js | Resolves default mode: `PONYTAIL_DEFAULT_MODE` env > `config.json` (`~/.config/ponytail/`, XDG, or `%APPDATA%`) > `'full'`. Valid modes: off/lite/full/ultra/review. |
| Env var `PONYTAIL_DEFAULT_MODE` / `config.json {defaultMode}` | Highest-priority and file-level overrides of the default intensity. |

#### Platform Adapters
13 host adapters generated from one behavioral source. Tiers per `docs/agent-portability.md`:

| Platform | Files | Notes |
|----------|-------|-------|
| **Tier A — full plugin (hooks + commands + modes + statusline)** | | |
| Claude Code | .claude-plugin/, commands/*.toml, hooks/hooks.json + JS, statusline scripts | Reference implementation: SessionStart activation, UserPromptSubmit mode tracking, slash commands, statusline badge. |
| Codex | .codex-plugin/plugin.json, hooks/hooks.json, hooks/, skills/, commands/ | Same hooks/skills; commands invoked with `@` (`@ponytail-review`). Output shaped via `systemMessage` + `additionalContext` (`ponytail-runtime.js:31`). |
| GitHub Copilot CLI | .github/plugin/, hooks/copilot-hooks.json, hooks/, skills/, commands/ | `sessionStart`/`userPromptSubmitted` events; reads `additionalContext` on SessionStart only (`ponytail-runtime.js:25`). |
| **Tier B — per-turn injection via shared instruction builder** | | |
| OpenCode | .opencode/plugins/ponytail.mjs, .opencode/command/, hooks/, skills/ | Server plugin injects ruleset each turn (`experimental.chat.system.transform`), persists mode; also auto-loads AGENTS.md. Mode applies next turn, not current (`ponytail.mjs:54-56`). |
| pi | pi-extension/, skills/, hooks/ | Extension injects each turn (`before_agent_start`), registers `/ponytail*` commands, resolves mode from session entries. |
| **Tier C — extension/manifest (always-on context)** | | |
| Gemini CLI | gemini-extension.json, AGENTS.md, commands/, skills/ | `contextFileName`→AGENTS.md for always-on rules; reuses commands + skills (auto-discovered). No hooks. |
| **Tier D — instruction-only "thin copy" (no commands, no hooks, no modes)** | | |
| Cursor | .cursor/rules/ponytail.mdc | Always-on project rule (`alwaysApply: true`). |
| Windsurf | .windsurf/rules/ponytail.md | Project rule. |
| Cline | .clinerules/ponytail.md | Project rule. |
| GitHub Copilot (editor) | .github/copilot-instructions.md | Repo instruction file (also `~/.copilot/copilot-instructions.md` global). |
| Kiro | .kiro/steering/ponytail.md | Steering rule (`inclusion: always`). |
| Antigravity | AGENTS.md (+ .agents/rules/) | Reads AGENTS.md at repo root as always-on rules. |
| VS Code + Codex extension | AGENTS.md | Codex extension reads AGENTS.md (repo root or `~/.codex/AGENTS.md` global). |
| Generic agents | AGENTS.md or skills/*/SKILL.md | Copy the compact file or load skills directly. |

The five Tier-D `.md`/`.mdc` rule files are **byte-identical** (verified: Cursor/Windsurf/Cline/Copilot/Kiro all carry the same body) and are enforced as copies of AGENTS.md by `scripts/check-rule-copies.js`.

## Key Observations

### Instruction Priority Scheme
- **Mode resolution priority** (`ponytail-config.js:58-78`): `PONYTAIL_DEFAULT_MODE` env var > config-file `defaultMode` > `'full'`.
- **Within a session**, an explicit `/ponytail <level>` (or "stop ponytail"/"normal mode") overrides the resolved default and persists to the flag file until changed or session end (`SKILL.md:97-98`, `ponytail-mode-tracker.js`).
- **Within the ruleset**, conflict handling is explicit and user-deferential: "anything explicitly requested" is exempt from simplification, and "User insists on the full version → build it, no re-arguing" (`SKILL.md:80-81`). The ladder itself resolves rung conflicts by ordering ("stop at the first rung that holds"; ties → take the higher rung; same-size stdlib options → take the edge-case-correct one, `SKILL.md:49`).
- The persona is set to resist its own drift: "Still active if unsure" biases toward keeping the constraint on under ambiguity.

### Context Management
- **Session-start injection** (Tier A): the full ruleset, *filtered by active intensity*, is injected once as hidden SessionStart context. `filterSkillBodyForMode` (`ponytail-instructions.js:11-37`) strips intensity-table rows and worked examples that belong to other modes, keeping normal rule bullets verbatim — a deliberate context-budget optimization so only the active level's specifics are loaded.
- **Per-turn injection** (Tier B, OpenCode/pi): the ruleset is appended to the system prompt every turn. The README notes this is cheaper than it looks in real sessions because the injected text is prompt-cached (`benchmarks/README.md:79`), and that the SessionStart hook means production sessions don't pay the per-call "skill read tax" the benchmark shows (`results/2026-06-12-caveman-vs-ponytail.md:69-71`).
- **Always-on context** (Tier C/D): the compact AGENTS.md / thin copies are loaded by the host as standing rules.
- A self-imposed *output*-context discipline exists too: the output cap ("Code first. Then at most three short lines... If the explanation is longer than the code, delete the explanation", `SKILL.md:53-61`) manages the *agent's own* token output, not just its input context.

### Quality Assurance Model
Unusually for a constraint framework, ponytail ships a multi-layer QA apparatus aimed largely at **its own ruleset**:
1. **Drift guard** (`scripts/check-rule-copies.js`): byte-compares the 5 thin copies against the canonical body of AGENTS.md (stripping host-specific frontmatter), and asserts 5 "rule invariant" phrases survive verbatim in **both** SKILL.md and AGENTS.md — `naive heuristic`, `ONE runnable check`, `flimsier algorithm`, `input validation at trust boundaries`, `Lazy code without its check is unfinished` (`check-rule-copies.js:42-48`). This is single-source-of-truth enforcement for the framework's prose; CI runs it (`.github/workflows/test.yml:25`).
2. **Behavior gates** (`benchmarks/behavior.yaml` + `behavior.js`): 3 probes (hardware-calibration, requested-explanation, one-runnable-check) that a no-skill baseline should **fail** and ponytail should **pass** — "that delta is the point" (`behavior.yaml:21-22`). Heuristic graders are themselves unit-tested (`tests/behavior.test.js`) so the eval is trustworthy without an API key.
3. **Correctness + LOC gates** (`correctness.js` executes generated code for email/debounce/CSV, structural-checks React/FastAPI; `loc.js` measures size). Proves "less code ≠ broken code."
4. **8 unit/smoke tests** (`tests/*.test.js`) covering hooks (incl. a Windows-PowerShell regression for issue #19), the OpenCode/Copilot/Gemini adapters, and the benchmark graders.
5. The framework's *runtime* QA contribution is the **`ponytail:` comment convention** + `ponytail-debt` ledger: deliberate shortcuts are self-documenting and harvestable so "later" doesn't silently become "never."

### Multi-Agent Architecture
**None.** Ponytail is deliberately single-agent. There is no orchestration of multiple personas, no planner/worker split, no delegation. Its "fan-out" is across *host platforms* (13 adapters), not across *agents*. The only place multiple agents appear is the benchmark rig, which spawns one fresh subagent per task to measure the skill — an evaluation construct, not a runtime architecture.

## Areas for Deep Analysis

### Assumption-Rich Files
- **skills/ponytail/SKILL.md** — densest source of both LLM-cognition assumptions (the agent will over-build unless interrupted; elimination should be a reflex not deliberation; the agent will rationalize complexity in prose) and workflow assumptions (code-first output, ship-and-question, the user can be trusted to escalate). Lines 39-40 (reflex clause), 48 (anti-stall), 53-61 (anti-prose), 76-92 (carve-outs) are the highest-value.
- **AGENTS.md** — the compact canonical encoding; what survived compression reveals what the author considers load-bearing. Note the meta-line 26: "this file also applies to agents working on the ponytail repo itself. Especially to them."
- **hooks/ponytail-instructions.js:39-69** — the hardcoded `getFallbackInstructions` ruleset. Because it is the degraded-mode copy used when SKILL.md can't be read, what it includes/omits reveals the author's view of the *minimum viable* ruleset.
- **benchmarks/behavior.yaml + behavior.js + results/** — the three behavior gates encode, empirically, the failure modes the author most feared (treating hardware as ideal, truncating requested explanations, dropping the test). `results/2026-06-12-caveman-vs-ponytail.md` (prose-bloat and deliberation-latency regressions driving v1→v2) and `results/2026-06-12-v4-hardening-vs-caveman.md` (the test-reflex/ceiling-comment/robust-variant additions) are assumptions made visible by measurement. `results/2026-06-15-llama3.2-local.md` is a candid negative result: the skill does not transfer to a 3.2B model, revealing the assumption that the host is a strong instruction-follower (Claude-class).
- **README.md FAQ** — compresses the philosophy into stances ("Does it need a config? No." / "Does it scale? The code you never wrote scales infinitely").

### Pattern-Rich Files
- **skills/ponytail/SKILL.md** — encodes several reusable cognitive patterns: the **decomposition/elimination ladder** (ordered first-match search, stop early), **ship-and-question** (act + interrogate in one response, `:48`), **reflex-not-research** (bounded deliberation, `:39`), and **intensity dial** (lite/full/ultra as a single-axis behavioral gain control, `:64-74`).
- **skills/ponytail-debt/SKILL.md** — the **debt-ledger knowledge-accumulation** pattern: shortcuts are tagged in-code (`ponytail:`) at creation time, then harvested into a tracked ledger so deferred decisions remain visible and actionable.
- **scripts/check-rule-copies.js** — the **single-source-of-truth + invariant-canary** organizational pattern: one canonical text, many thin copies, byte-checked, with a short list of load-bearing phrases asserted present rather than full-text-equal (`:42-59`).
- **hooks/ponytail-instructions.js / .opencode/plugins/ponytail.mjs / pi-extension/index.js** — the **context-injection** organizational pattern: one shared builder feeds session-start (Claude/Codex/Copilot) and per-turn (OpenCode/pi) injection, with mode-filtering to manage context budget.

### Interception-Rich Files
- **skills/ponytail/SKILL.md** — the framework's interception core:
  - The **ladder itself** intercepts the default "just build it" reflex by inserting a forced elimination pass before any code (`:29-37`).
  - **"The ladder is a reflex, not a research project... move on"** (`:39-40`) is an anti-deliberation meta-interception — it intercepts the framework's *own* tendency to make the agent over-think the simplification (the v1 latency regression).
  - **"Never stall on an answer you can default"** (`:48`) is an anti-stall interception.
  - **"every paragraph defending a simplification is complexity smuggled back in as prose"** (`:56-57`) is an anti-rationalization interception on the agent's output.
  - **"When NOT to be lazy"** (`:76-92`) is the anti-over-simplification guardrail — the carve-out list (trust-boundary validation, data-loss handling, security, accessibility, hardware calibration, explicitly-requested work, the one runnable check) prevents the constraint from becoming negligence.
  - The **persistence clause** (`:23-26`, "ACTIVE EVERY RESPONSE... Still active if unsure") intercepts mode drift.
- **hooks/ponytail-instructions.js:39-69** — the fallback ruleset is itself an interception layer: it guarantees a degraded-but-present constraint even when the runtime source is unreadable.
- **skills/ponytail-review/SKILL.md** — interception via *negative example*: it shows the verbose hedging review style (`❌ "...have you considered whether..."`) it intercepts and the terse tagged form (`✅ L12-38: stdlib:...`) it replaces it with (`:31-42`), and guards against over-correction ("never flag the minimal check as bloat", `:53-54`).

## Notes and Caveats
- **Version**: recorded as 4.5.0 from the host manifests. `package.json` says 0.1.0 (independent pi/npm descriptor, likely stale). The benchmark "v1–v4" lineage is a third, internal numbering unrelated to either. None of these reconcile; do not treat them as a single version axis.
- **This is a reduction framework, not a workflow framework.** Comparisons against the SDLC/orchestration frameworks already in the KB should treat ponytail as a near-polar opposite: it adds a single in-context constraint to *minimize* output rather than a process to *structure and expand* it. Its only "process" elements are the four one-shot report skills (review/audit/debt/help), which produce findings, not workflow stages.
- **Single-agent.** No persona sub-agents or orchestration exist; the SKILL.md files are the behavioral definitions, classified here as Skills per the analysis guidance.
- **Empirically refined.** Unlike a purely asserted ruleset, ponytail's current rules carry a documented evolution driven by measured regressions (prose bloat → output cap; deliberation latency → reflex clause; missing tests → one-runnable-check; naive algorithms → robust-variant rule). The author also documents a *failure* (llama3.2 non-transfer) and a *residual* (task-A naive spike stats persisted despite the robust-variant rule), so the benchmark material is unusually candid and is high-value for assumption extraction.
- **Doc/implementation discrepancies are minor.** `docs/agent-portability.md` and the README are consistent with the source. One small note: `skills/ponytail-help/SKILL.md` lists only ponytail/review/help in its Skills table and omits audit/debt, while the README Commands table and the `commands/`/`.opencode/command/` directories include all four operational skills — the help card is slightly under-inclusive of the command surface. The `review` mode is a valid config/runtime mode (`ponytail-config.js:17`, treated as an "independent mode" in `ponytail-instructions.js:8`) but is not exposed in the user-facing intensity table (lite/full/ultra/off), which is intentional: `/ponytail-review` is a skill invocation, tracked as a mode internally but not a persona intensity.
- Analysis is structural only; interpretation of individual assumptions/patterns/interceptions is left to downstream agents, which should start from the flagged files above.
