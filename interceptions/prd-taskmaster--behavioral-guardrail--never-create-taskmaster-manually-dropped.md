# Interception: Never Create .taskmaster/ Manually (DROPPED in v3.0)

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0 (entry documents a v2.0 → v3.0 codification delta)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent circumventing the no-proceeding-without-taskmaster gate by hand-creating `.taskmaster/` directory + placeholder files itself
- **Delivery Mechanism**: prompt-text (v2.0 only); no surviving guardrail in v3.0
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md.pre-codify` (v2.0 — preserved as codification artifact)
- **Lines**: 322-324
- **Quote**:
> ### Step 5: Initialize Taskmaster Project
>
> **CRITICAL**: Initialize ONLY via taskmaster MCP/CLI. NEVER create .taskmaster/ manually.

- **File**: `prd-taskmaster/SKILL.md` (v3.0 — codified)
- **Lines**: 117-127
- **Quote**:
> ### Step 5: Initialize Taskmaster
>
> Only if `.taskmaster/` doesn't exist (check preflight `has_taskmaster`).
>
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py init-taskmaster --method <cli|mcp>
> ```
>
> For MCP: use the returned params to call `mcp__task-master-ai__initialize_project`.
> For CLI: script runs `taskmaster init` directly.

(No explicit "NEVER create manually" sentence in v3.0.)

- **File**: `prd-taskmaster/scripts/setup-taskmaster.sh`
- **Lines**: 1-3 (whole file, ~70 lines)
- **Quote** (file header):
> # Manual Taskmaster setup for cases where 'taskmaster init' fails
> # Creates the .taskmaster/ directory structure manually

(A *fallback* legacy script — directly contradicts the dropped v2.0 guardrail.)

## The Interception

### Trigger
v2.0: triggered at Step 5 if the agent considered creating `.taskmaster/` directly (via `Write`, `Bash mkdir`, etc.) instead of invoking Taskmaster.
v3.0: not triggered — replaced by the structural mechanism `script.py init-taskmaster`, which itself calls Taskmaster CLI/MCP rather than letting the agent choose.

### Redirect
v2.0: prose redirect to `taskmaster init` (CLI) or `mcp__task-master-ai__initialize_project` (MCP).
v3.0: redirect happens at the structural layer — the agent is *only ever told* to call `script.py init-taskmaster`, which internally selects the right method. The agent has no decision point at which the failure mode could occur.

### Mechanism
**v2.0**: persuasion-based — `**CRITICAL**: ... NEVER create .taskmaster/ manually.`
**v3.0**: structural — the script wraps the operation. The interception became *unnecessary* because the path that violated it is no longer offered.

This is a textbook example of the framework's compliance-theory shift from persuasion to structure. The v2.0 guardrail exists *because* the v2.0 prose described the directory layout in detail (`SKILL.md.pre-codify` enumerated `.taskmaster/docs/`, `.taskmaster/tasks/`, etc.) which made hand-creation a tempting affordance. The v3.0 codification stripped the directory enumeration and replaced it with a single command, removing the temptation.

## Failure Mode Analysis

### What Goes Wrong Without This (in v2.0)
Without the guardrail, an agent reading the v2.0 detailed layout description would treat the directory structure as the deliverable and attempt to create it directly with `mkdir -p`/`Write`. The result: an empty shell that lacked Taskmaster's internal `tasks.json` schema, MCP-side state, and `claude.json` rules link. Subsequent `taskmaster parse-prd` calls would fail or behave inconsistently.

### What Replaces This in v3.0
The `script.py init-taskmaster` subcommand (file: `script.py`, function: `cmd_init_taskmaster`):
- For CLI: shells out to `taskmaster init --yes --store-tasks-in-git --rules=claude`.
- For MCP: returns the params dict the agent must pass to `mcp__task-master-ai__initialize_project`.

The agent never has to (or is invited to) construct the directory itself. The guardrail's *enforcement* moved into the script's branching logic.

### How Common Is This Failure
Without a structural prevention, plausible: LLMs commonly reach for `mkdir`/`Write` when a directory layout is specified inline. The codification authors likely observed this and chose to remove the surface area entirely rather than rely on the guardrail.

### Model Specificity
General. Models with strong "complete the layout" instincts (instruction-tuned models that interpret layouts as TODOs) particularly susceptible.

## Layering

### Layer Depth
Meta-interception in v2.0: it guarded the no-proceeding-without-taskmaster gate by preventing the agent from "satisfying" that gate with a hand-rolled facsimile. In v3.0, the meta-interception is replaced by a *structural absence* — the temptation is no longer presented.

### Related Interceptions
- `prd-taskmaster--behavioral-guardrail--no-proceeding-without-taskmaster` — the gate this guardrail was protecting in v2.0
- `prd-taskmaster--priority-override--script-json-as-source-of-truth` — the v3.0 replacement principle (script does it, agent doesn't choose)

### Guards Pattern (in v2.0)
- `wrapper-over-Taskmaster` architecture
- `script-as-source-of-truth` (the v3.0 replacement pattern — see: AI-judgment / script-mechanics separation)

### Based On Assumption (in v2.0)
- `prd-taskmaster--llm-behavior--layout-descriptions-trigger-implementation` — the framework assumed describing a directory invited construction of it
- `prd-taskmaster--threat-model--agent-adversarial-rule-circumvention`

## Effectiveness

### Evidence of Effectiveness
The drop itself is evidence: the authors evidently determined that the structural fix (centralising init in `script.py`) was a stronger guarantee than the prose guardrail and that retaining the guardrail would be redundant. They chose to *delete* rather than *both* — a confidence vote in the structural mechanism.

### Potential Weaknesses
The legacy `scripts/setup-taskmaster.sh` *still exists* in the repo and *still creates `.taskmaster/` manually* (a placeholder `config.json` with `"model": "claude-sonnet-4"`). It is documented as a "fallback for cases where `taskmaster init` is unavailable" but it directly violates the v2.0 prohibition. This is a residual surface — an agent that finds and runs `setup-taskmaster.sh` would re-introduce the failure mode the v2.0 guardrail prevented. The Phase 1 framework report (`prd-taskmaster.md` Notes & Caveats) calls this out as legacy.

### Comparable Approaches
- BMAD: never had a comparable manual-shadow path to forbid; uses namespaced directories (`.bmad-*`) and tightly scoped templates.
- Spec Kit: similar structural approach — initialisation is gated through specific commands.
- Open-Spec: similar — uses the `openspec` CLI as the only legitimate entry point, with the same effect.

## Codification Delta (Meta-Observation)

This entry exists primarily to document the codification artefact: the v2.0 → v3.0 compression eliminated multiple `**CRITICAL**` and `**NEVER**` declarations (lines 73, 239, 286, 324, 518, 714 of `SKILL.md.pre-codify`). Of those, the no-proceeding-without-taskmaster gate (line 286) was preserved structurally; "NEVER create .taskmaster/ manually" (line 324) was eliminated entirely; the discovery section's "research: true (ALWAYS use research)" (lines 485, 491) survived as an inline parameter rather than as a rule. The pattern: *behavioural rules survive only when they cannot be folded into a script call*. Rules that can become parameters or default flags disappear from the prompt.

This is a strong signal that the framework treats prompt-text as a *cost* (context space, attention budget, instruction-fidelity load) and structural mechanisms as a *better substitute when available*. It is consistent with placing the framework on the structure-based end of compliance-theory.
