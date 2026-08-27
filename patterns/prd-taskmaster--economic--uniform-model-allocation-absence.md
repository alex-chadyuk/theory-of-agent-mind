# Pattern: Uniform Model Allocation (Absence of Model Tiering)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent (the absence of a tiering mechanism is itself a design choice)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md (frontmatter + entire body)
- **Lines**: 1-303
- **Quote**: SKILL.md frontmatter declares no model preference; the body contains zero references to model selection, tiering, or per-stage model assignment. The skill operates against whatever model the host platform (Claude Code, optionally Codex) provides.

### Additional Occurrences
- `scripts/setup-taskmaster.sh` (legacy bootstrap) is the **only file in the repo** that names a specific model — it writes a placeholder `.taskmaster/config.json` with `"model": "claude-sonnet-4"`. This file is explicitly described in the framework report as a "fallback" / "legacy/standalone bootstrap" not in the v3.0 flow. The active path (`script.py:cmd_init_taskmaster`) does not write a model field.
- `script.py` (1080 lines, 11 subcommands) — no subcommand selects, recommends, or tiers a model. Validation, task-count, USER-TEST insertion, script generation, etc. are all model-agnostic.
- `templates/CLAUDE.md.template` (~14 KB, the workflow guide injected into the host project) — references `blind-validator`, `Explore`, `general-purpose`, and `research-squadron` agents (lines 181–248) but does not specify model choices for any of them. Agent thoroughness is parameterized by *time budget* ("quick < 30s / medium 1–2min / very thorough 3–5min", lines 217–219), not by model selection.
- `reference/taskmaster-integration-guide.md`, `reference/validation-checklist.md`, both PRD templates — silent on model selection.
- `script.py:_SCRIPT_LEARN_ACCURACY` (the calibration loop that runs every 10 tasks) measures *time* variance and produces a `adjustment_factor`. It does not model-shop based on past performance.
- The 4 execution modes (`SKILL.md:237-247`) tier *concurrency and oversight*, not models. Full Autonomous (Mode 3) increases parallelism but does not switch to a cheaper/faster model.

## Pattern Description

PRD-Taskmaster has **no model tiering layer at all**. Compare this to peer frameworks where the same task could be done by different models with different cost/quality profiles:

- **BMAD** (`bmad--economic--model-tiering-cost-optimization.md`, `bmad--economic--model-tiering-in-party-mode.md`): per-agent and per-mode model assignments.
- **Claude Code** (`claude-code--economic--model-tiering-haiku-for-exploration.md`): explicit haiku-for-exploration cost optimization.
- **Get-Shit-Done**: tiered Opus/Sonnet/Haiku assignments per workflow stage.

PRD-Taskmaster's framework surface — `SKILL.md` (the codified skill), `script.py` (1080 lines of mechanics), `CLAUDE.md.template` (the workflow guide for host projects), 5 runtime utilities, 2 PRD templates, 2 reference docs — contains zero model-selection logic. The only model name anywhere is the legacy fallback bootstrap that's not in the v3.0 flow.

Absences are economic signals. The framework is making one of three implicit claims:

1. **"The host platform's default model is sufficient for everything"** — i.e., the framework assumes a single Sonnet-or-better tier is available and does not differentiate stages by complexity.
2. **"Structural process matters more than model choice"** — i.e., a well-designed 12-step workflow + 13-check validator + USER-TEST cadence dominates whatever marginal gain a smarter model would provide.
3. **"Users should not be asked to make this choice"** — i.e., the framework refuses to expose model selection because users would pick badly or be paralyzed.

Evidence for which claim is operative: the framework invests heavily in **structural and procedural quality** (validation rubric, vague-word interception, USER-TEST cadence, blind-validator gate, TDD discipline injected via CLAUDE.md). It invests **nothing** in model-aware cost engineering. This pattern strongly suggests claim (2): the framework's authors believe that **structural process > model choice** for the kinds of problems it's used on, and that exposing model tiering would add user-facing complexity without proportional benefit.

## Underlying Theory

The framework's implicit position is that **LLM intelligence is sufficient when the spec is good enough, regardless of model tier within the platform's competent range**. This is the natural complement to the "Planning is 95% of the work" slogan: if the spec is the dominant variable in outcome quality, then model variation within a competent class is a second-order effect.

A second belief is operating: **deterministic mechanics (script.py) substitute for model intelligence at the most cost-sensitive stages**. PRD validation, task-count calculation, USER-TEST generation, vague-word detection — all of these are done in Python, not in the LLM. The framework's separation of concerns ("AI handles judgment; script handles mechanics" — `SKILL.md:21`) is the framework's substitute for model tiering: instead of using a cheaper model for mechanical work, it uses **no model at all** for mechanical work.

A third belief: **users should not be exposed to model-economy decisions**. The 4-mode autonomy ladder gives users a speed/oversight knob; the 2-template choice gives users a spec-depth knob; but no knob exists for model tiering. The framework's authors apparently judged model-selection as too low-level for the user persona to engage with.

## Mechanism

### Structure

The framework's cost-management strategy is a two-layer split:

| Layer | Cost-management mechanism | Effort allocation |
|---|---|---|
| Mechanical (deterministic) | Python scripts; no LLM call | Validation, scoring, task-count, checkpoint generation, time tracking, accuracy learning, security audit, rollback |
| Judgmental (LLM) | Whatever model the host platform provides | Discovery questions, PRD content authoring, mode recommendation, autonomous execution |

There is no third layer for "lightweight LLM judgment" (e.g., haiku for simple extraction). The framework collapses this layer into the mechanical layer via Python.

### Enforcement

- **Script-first design** (`SKILL.md:21`): "AI handles judgment (questions, content, decisions); script handles mechanics." This is the framework's substitute for model tiering — instead of a cheaper model, use no model.
- **JSON-marshaled outputs** (`SKILL.md:25`): "All script commands output JSON." Bounds the agent's context cost regardless of model size.
- **Heavy artifacts loaded on demand**: `templates/CLAUDE.md.template` is read with `Read` tool only at Step 10.5; the two PRD templates are loaded only at Step 6 via `script.py load-template`. No preloading.

### Variations

- **None at the model layer.** The single concession is the legacy `setup-taskmaster.sh` writing `"model": "claude-sonnet-4"` into a placeholder config — but this is not used by the v3.0 flow.
- **Codex support** (`README.md:77-119`, `templates/CLAUDE.md.template:27-48`) is declared "untested" and is platform-substitution, not model-tiering. The framework treats Codex as a peer host platform, not as a different model tier.

## Cross-References

### Relies On Assumptions
- **The host platform provides a single competent default model** (Sonnet or better). The framework breaks if run on a host that defaults to a model that fails validation-driven workflows.
- **Mechanical work is large enough relative to judgmental work** that scripting it captures most of the cost-tiering benefit a smaller model would provide.
- **Users do not want a model-selection knob** — exposing one would harm UX more than the cost savings would help.
- **The `numTasks` formula and 13-check validator are robust across model tiers** — i.e., the framework does not need to recalibrate its rubric for different model strengths.

### Protected By Interceptions
- **Vague-word penalty** (`script.py:451-467`) — partially compensates for any model's tendency to pass through vague spec language by intercepting it in Python at validation time.
- **Blind-validator gate** (`templates/CLAUDE.md.template:348-370`) — provides a quality floor that does not depend on the executing model's self-assessment honesty (the validator agent works without seeing the implementation).

### Composes With Patterns
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — model-tiering absence is only defensible if spec quality is the dominant variable. The two patterns are economically co-implied.
- **Codification context-budget trade** (`prd-taskmaster--economic--codification-context-budget-trade.md`) — the framework's compression of v2.0 prose into v3.0 structure is the model-economy substitute: shorter prompts cost less *regardless of model tier*.
- **Context-budget via agent delegation** (`prd-taskmaster--economic--context-budget-via-agent-delegation.md`) — using sub-agents to "save main context" is the framework's substitute for model-routing economics.

### Instances Across Frameworks
- **BMAD** explicitly tiers models per-agent and per-mode. PRD-Taskmaster does not.
- **Claude Code** uses haiku-for-exploration as a cost optimization. PRD-Taskmaster does not.
- **Get-Shit-Done** uses Opus for planning, Sonnet for execution, Haiku for cheap checks. PRD-Taskmaster does not.
- **Spec Kit** is similarly silent on model tiering, relying on constitutional artifacts and uniform model use. **PRD-Taskmaster's pattern most resembles Spec Kit's**: both frameworks invest in upstream artifact quality and treat model choice as out-of-scope.
- **Superpowers** does not tier models within a workflow.

### Theory Linkage
This pattern is the negative-space evidence for PRD-Taskmaster's **quality-theory**: outcome quality is dominantly a function of spec quality and process structure, not of model selection within the competent range. It also reflects an **externalization-theory** position: the framework chooses *prosthetic cognition* (Python mechanics, JSON contracts) over *cognition-in-context* (smart-model token spending) wherever possible.

## Economic Attributes
- **Cost Tier**: low (in absolute terms — by not tiering, the framework forgoes potential savings, but it also avoids the implementation complexity of a tiering layer).
- **When to Skip**: The pattern *is* the skip — no tiering layer exists to disable. A user who wants to use a cheaper model must do it at the host-platform level, outside the framework.
- **Tradeoff**: Foregoes the cost savings BMAD-class frameworks achieve by routing simple tasks to cheaper models. In exchange, gains (1) implementation simplicity (one fewer abstraction in `script.py`), (2) user-facing simplicity (one fewer knob), (3) robustness across host-platform model changes (the framework does not break when a model is renamed or deprecated). Reveals an authorial belief that the cost optimization model tiering provides is not worth its complexity for this framework's intended use cases — or, equivalently, that structural process quality dominates marginal model-tier improvements at the spec-driven workflow level.
