# Pattern: Codification as Context-Budget Trade (Prose → Structure Compression)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent (revealed by the v2.0 → v3.0 transition; the codified form is mandatory once installed)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md (v3.0 codified) and SKILL.md.pre-codify (v2.0 retained as artifact)
- **Lines**: file-level — SKILL.md is ~9.6 KB / 303 lines; SKILL.md.pre-codify is ~37.5 KB / ~1320 lines.
- **Quote** (the codified preamble that names the principle):
> *"Smart PRD generation with deterministic operations handled by `script.py`.*
> *AI handles judgment (questions, content, decisions); script handles mechanics."*
> (`SKILL.md:21-22`)

### Additional Occurrences
- The pre-codify version embeds:
  - Full per-mode execution-prompt templates (`SKILL.md.pre-codify:1192-1284` — ~90 lines of inline prompt templates that the codified version replaced with two-line summaries at `SKILL.md:269-292`).
  - Full bash output examples and "claude says / user says" dialog scripts.
  - Full script-implementation walkthroughs (e.g., the accuracy-learning script at `SKILL.md.pre-codify:1043-1080` is now a single line in the codified version: "Trigger after every 10 tasks", with all logic moved into `_SCRIPT_LEARN_ACCURACY` inside `script.py`).
- The codified version pushes mechanics into `script.py` and reduces the SKILL body to "call this command, then proceed to Step N":
  - `SKILL.md:46-58` (Step 1 preflight) is ~12 lines; the equivalent in the pre-codify version (`SKILL.md.pre-codify:230-340` approx.) is ~110 lines of decision trees.
  - `SKILL.md:149-164` (Step 7 validation) is ~16 lines; the equivalent prose in pre-codify is ~150+ lines including full warning examples.
- Stylistic compression: emojis dropped (the pre-codify version has frequent ✅/❌/⚠️/📋 markers; the codified version has none in the workflow body), `**CRITICAL**` / `**FIRST ACTION**` emphasis stripped, dialogue scaffolding removed.
- **What was preserved**: the 12 numbered steps, the 13 discovery questions, the 4 execution modes, the every-5-tasks USER-TEST cadence, the existing-PRD branch logic, the gating "no proceeding without taskmaster".
- **What was added**: explicit "Script location: `~/.claude/skills/prd-taskmaster/script.py`" and "All script commands output JSON" preamble (`SKILL.md:24-25`); the AI-judgment / script-mechanics separation principle stated as the skill's *raison d'être*.

## Pattern Description

PRD-Taskmaster preserves an explicit codification artifact: `SKILL.md.pre-codify` (v2.0, ~37.5 KB) sits alongside `SKILL.md` (v3.0, ~9.6 KB) in the repository. The two files describe the same workflow; the codified version is **~4× smaller**. This is not a bug fix or feature change — it is a deliberate compression of prose-as-instruction into structure-as-instruction.

The economic decision the codification represents:

| Pre-codify (v2.0) | Codified (v3.0) |
|---|---|
| Prose-heavy, persuasion-led | Structure-heavy, declarative |
| Inline dialog scripts ("claude says / user says") | Step pointers ("Then proceed to Step N") |
| Inline output examples (full bash outputs, full prompt templates) | JSON contract ("All script commands output JSON") |
| Inline script implementations | Embedded as `_SCRIPT_*` strings in `script.py`, materialized on demand |
| Authority/emphasis prose ("**CRITICAL**", "**FIRST ACTION**", emojis) | Declarative imperative ("**No proceeding without taskmaster detected**") |
| ~37.5 KB token cost on every skill activation | ~9.6 KB token cost on every skill activation |
| Mode templates inlined (~90 lines) | Mode templates summarized (one-liners per mode) |
| Trigger conditions in prose | Trigger conditions in structural cues (preflight JSON fields) |

The framework's authors explicitly preserved the pre-codify version as a comparison artifact (it is checked into the repository, not deleted). This makes the codification act analyzable: the framework declares, by contrast, what it considers expendable prose vs. essential mechanics.

The economic claim is **load-bearing for the entire framework**: every time the skill activates in Claude Code, the codified `SKILL.md` is loaded into context. A 4× compression means a 4× context-budget reduction *per session*, plus reduced attention drift across the agent's reading of the workflow body.

## Underlying Theory

The framework's authors arrived at the belief that **prose-style instruction was no longer paying its token cost**. The pre-codify version is full of compliance-engineering devices (Cialdini-style authority cues, emoji emphasis, repeated warnings, dialog scaffolding) that aim to maximize LLM rule-following via persuasion. The codified version replaces these with **structural cues** (numbered steps, JSON-contract scripts, hard-block phrases, "Then proceed to Step N" pointers).

Three sub-beliefs underwrite the trade:

1. **Modern LLMs follow declarative imperatives reliably** without needing emphasis devices. The drop of `**CRITICAL**` and emoji emphasis is consistent with this.
2. **Mechanics belong in code, not prose**. The pre-codify version inlined ~650+ lines of script-implementation walkthroughs into the skill body; the codified version moves all of this into `_SCRIPT_*` constants in `script.py` and exposes only "call this command, get JSON" to the agent. The agent never reads the script bodies.
3. **Fewer tokens in skill body = better attention to the workflow's structural shape**. The 12 numbered steps are easier to follow when not interrupted by 90-line prompt-template inlines.

This is also a **diminishing-returns awareness signal**. The codification act itself implies the authors observed that additional prose was no longer reducing failure rates — at some point, more emphasis stops helping and starts costing tokens. The pre-codify version was preserved presumably because the authors wanted to retain a benchmark against which to compare the codified form's effectiveness.

## Mechanism

### Structure

**Compression layers from v2.0 → v3.0:**

| Compression layer | Pre-codify form | Codified form |
|---|---|---|
| Stylistic | Emoji-rich, prose-heavy, dialog-scripted | Plain markdown, numbered, declarative |
| Mechanical-vs-judgmental | Mechanics described in prose | Mechanics moved to `script.py`; SKILL.md only invokes |
| Output-format examples | Full multi-line examples | Single-line "Returns JSON: {fields}" |
| Mode templates | ~90 lines of per-mode execution prompts | One-line summaries; full templates in `_SCRIPT_*` |
| Script implementations | Inlined Python source | Embedded as triple-quoted strings; materialized on demand |

**Three-stage context-loading discipline (v3.0):**

1. **Skill activation** loads `SKILL.md` only (~9.6 KB).
2. **Per-step invocation** loads JSON output from `script.py <command>` (typically a few hundred bytes).
3. **Per-artifact load** uses `Read` tool only when needed (templates, validation checklist).

The codified version explicitly names this discipline: "Heavy artifacts ... are loaded only when needed via `script.py load-template` or `Read`, not preloaded into the agent's prompt" (synthesizing the framework report's Context Management section).

### Enforcement

- **Codified `SKILL.md` is the active skill**: the v3.0 version is what `install.sh` copies into `~/.claude/skills/prd-taskmaster/`. The pre-codify version is preserved in the repo for analysis but is not loaded.
- **Script-output JSON contract**: enforced by all 11 `script.py` subcommands emitting structured JSON. The agent does not read prose explanations of script behavior — it reads JSON fields.
- **No fallback to prose**: there is no path in the codified workflow that loads `SKILL.md.pre-codify` as supplementary context.

### Variations

- **The pre-codify file is retained** as a diff-able artifact, not as runtime fallback. Phase 1 noted this is "preserved for diff/diagnostic purposes" — an authoring practice, not an execution path.
- **Reference docs (`reference/taskmaster-integration-guide.md`, `reference/validation-checklist.md`) remain prose-heavy** — these are advisory companions for human readers, not loaded by the skill workflow. They preserve prose because their cost basis is different (human reading, not LLM context budget).
- **`templates/CLAUDE.md.template` remains prose-heavy** (~14 KB injected into the host project) — but this is loaded once at Step 10.5, not on every skill activation. Different cost amortization profile.

## Cross-References

### Relies On Assumptions
- **Modern LLMs are reliable enough at declarative imperatives** that emphasis devices are unnecessary.
- **JSON-marshaled script outputs are unambiguous** to the agent, replacing prose explanations.
- **Token cost of skill body is non-trivial** — i.e., a 4× reduction in `SKILL.md` size is worth the codification effort.
- **Workflow structure (the 12 numbered steps) is the load-bearing element**, not the prose around it.

### Protected By Interceptions
- **JSON contract** (`SKILL.md:25` — "All script commands output JSON") prevents prose-creep back into script outputs.
- **The "Then proceed to Step N" pointers** force structural navigation rather than prose-driven flow control.
- **Hard-block phrases** ("**No proceeding without taskmaster detected**" at `SKILL.md:85`) preserve necessary emphasis without resorting to emoji or repetition.

### Composes With Patterns
- **Uniform model allocation absence** (`prd-taskmaster--economic--uniform-model-allocation-absence.md`) — both patterns reflect the same authorial preference: choose structure over model intelligence wherever possible.
- **Context-budget via agent delegation** (`prd-taskmaster--economic--context-budget-via-agent-delegation.md`) — the same context-budget logic at a different scale (sub-agents save main-context tokens; codification saves skill-body tokens).
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — codification moved validation logic into Python; the three-layer stack is the verification side of "AI judgment / script mechanics" separation.

### Instances Across Frameworks
- **Claude Code's invisible scaffolding** is a comparable structural-instruction approach — system reminders are short and structural, not prose-heavy.
- **Spec Kit's** constitutional artifacts and structured spec format are similar in spirit — but Spec Kit was always structure-first, where PRD-Taskmaster *transitioned* to structure-first.
- **Get-Shit-Done's `/sprint`-style fast paths** use compressed prose — but GSD has not preserved a pre-codification artifact for comparison.
- **BMAD** retains heavy prose in agent persona definitions; no comparable codification compression.
- **Superpowers** is heavily prose-led with persuasion devices (analogies, identity framing) — the opposite end of the spectrum from PRD-Taskmaster v3.0.

### Theory Linkage
This pattern is the framework's most direct **compliance-theory** instrument. The v2.0 → v3.0 transition is a documented move along the `persuasion-based ←→ structure-based` spectrum: v2.0 used persuasion devices (emphasis, emoji, repetition, dialog framing); v3.0 uses structural constraints (numbered steps, JSON contracts, script delegation). PRD-Taskmaster v3.0 sits firmly on the structure-based end, and the preservation of v2.0 as artifact lets analysts trace the migration.

It also reflects an **externalization-theory** position: cognition is moved out of the skill prompt (cognition-in-context) and into Python (`script.py`) and external artifacts (templates, reference docs) — *prosthetic cognition* for the mechanical layer.

## Economic Attributes
- **Cost Tier**: low (codified version) — ~9.6 KB skill body vs. ~37.5 KB pre-codify. Per-session token savings × frequency-of-skill-activation.
- **When to Skip**: The codified form is the only path. The pre-codify form is retained for analysis, not as a fallback.
- **Tradeoff**: Buys context-budget savings (4× reduction in skill body) and improved structural attention (the 12 steps are easier to follow without 90-line inlines). Sacrifices the persuasion-led compliance devices that v2.0 relied on — i.e., the framework now bets on declarative imperatives being sufficient. Sacrifices in-place documentation (someone reading `SKILL.md` cold gets less prose explanation; they have to consult `reference/` separately). Reveals an authorial belief that **token economy matters at the skill-body level**, and that **mechanical work cleanly separable into Python should be pulled out of the prompt**.
