# Theory: Bifurcated Compliance — Structural for the Skill Itself, Persuasive for the Output Artifact

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: compliance-theory
- **Spectrum Position**: strongly structure-based for the skill body (post-codification); persuasion-based for the generated host artifact (`CLAUDE.md.template`)
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes that *during the skill's own runtime*, agent compliance is best engineered by routing every objective decision through deterministic Python (`script.py` JSON outputs are law), while *after the skill exits*, compliance over the host project must be engineered by writing persuasion-saturated TDD-discipline language into a project-local `CLAUDE.md` that the host agent reads on every subsequent session. The framework therefore holds two compliance theories simultaneously, applied in two different scopes. The split is not accidental — it is visible in the v2.0 → v3.0 **codification artifact**: the skill body shed its `**CRITICAL**`/`**FIRST ACTION**` markers and emojis (4 → 0, 1 → 0), while the `CLAUDE.md.template` retained MANDATORY/Never-Do/STOP-word phrasing verbatim. The authors' bet is that *structural* prescriptiveness (numbered steps, JSON gates, formula-derived task counts) is **substitutable for** typographic prescriptiveness (caps, bold, emphasis) where the framework can directly observe the agent — but **not substitutable** where it cannot, i.e., once handoff to host execution has happened. There, persuasion is the only available lever.

## Spectrum Positioning

### The Spectrum
- `persuasion-based` ←——————→ `structure-based`
  - **persuasion-based**: caps, MANDATORY, NEVER, STOP-words, authority language, social-proof framing, identity invocation, commitment devices.
  - **structure-based**: deterministic gates, JSON contracts, decision-tree routing, dependency-graph blocks, fresh-context resets, file-ownership rules.

### This Framework's Position
**Strongly structure-based for the framework's own runtime**, with a clear historical trajectory toward this end of the spectrum:

1. The skill's manifesto sentence is `AI handles judgment (questions, content, decisions); script handles mechanics` (`SKILL.md:21-22`). Every objective decision (PRD presence, taskmaster method, vague-language detection, task count, validation grade, USER-TEST insertion, crash state) is delegated to `script.py` and routed via JSON.
2. The codification diff (`SKILL.md.pre-codify` → `SKILL.md`) compressed 37 KB of prose-with-emphasis into 9.6 KB of numbered structure: emojis dropped, dialog templates removed, all `**CRITICAL**` markers eliminated, all `**FIRST ACTION**` markers eliminated. What was *preserved*: the 12 numbered steps, the JSON-routing language, the gate phrases.
3. `interceptions/...script-json-as-source-of-truth` is the load-bearing priority hierarchy: filesystem state (via JSON) > user claims > agent recollection. The agent does not argue with the script.
4. The single piece of persuasion language that survived codification — `**No proceeding without taskmaster detected.**` — is the most-load-bearing rule and is structurally enforced by `cmd_detect_taskmaster` returning `none`.

**Persuasion-based for the generated `CLAUDE.md.template`** — and *only* there:

5. `CLAUDE.md.template:88-95` "If you catch yourself: → STOP" is pure psychological self-monitoring (Superpowers register).
6. `CLAUDE.md.template:54-65` MANDATORY: Test-Driven Development; `633` "TDD is not optional".
7. `CLAUDE.md.template:591-601` 8-item Never-Do list with checkmarks/crosses.
8. `CLAUDE.md.template:14-15` recursive slogan ("Tests are 95% of planning").

The bifurcation is the framework's central theoretical bet: structural compliance reaches as far as the script's JSON outputs reach; beyond that, only persuasion + idempotent context injection (the `Glob` pre-check at Step 10.5) can reach.

### What the Opposite Would Look Like
A purely persuasion-based framework (Superpowers, BMAD's prose-heavy registers) would:
- Use authority-laden prose throughout the skill body itself.
- Encourage the agent to internalize rules via repeated emphasis rather than route around its judgment via scripts.
- Not have a `script.py` at all — every operation would be prompted as agent action.

A purely structure-based framework (Spec Kit's structural correction without persuasion) would:
- Refuse to ship a `CLAUDE.md.template` containing MANDATORY/STOP-words.
- Substitute structural enforcement (pre-commit hooks blocking commits without test files) for the prose injunctions.
- Have no language designed to be psychologically self-monitored.

PRD-Taskmaster is neither: it explicitly chose to be one for itself and the other for its output, presumably because the host environment cannot be assumed to support structural enforcement (it's not the framework's repo).

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--llm-behavior--compliance-via-script-as-source-of-truth.md` — The structural half of the theory.
- `assumptions/prd-taskmaster--llm-behavior--codification-from-prose-to-structure.md` — The within-framework movement along the spectrum (v2 → v3).
- `assumptions/prd-taskmaster--llm-behavior--imperative-tone-for-instruction-fidelity.md` — Residual persuasion in the surviving structural prose.
- `assumptions/prd-taskmaster--agent-capability--json-as-truth-substrate.md` — JSON routing as the structural mechanism.
- `assumptions/prd-taskmaster--llm-behavior--self-monitoring-via-if-you-catch-yourself.md` — The persuasive half of the theory (in CLAUDE.md.template).
- `assumptions/prd-taskmaster--llm-behavior--prompt-sensitivity-step-numbering-and-bold.md` — Belief that numbered structure is more durable than prose emphasis.

### Patterns Explained
- `patterns/prd-taskmaster--organizational--pipeline-twelve-step.md` — Structural compliance via numbered ordering.
- `patterns/prd-taskmaster--behavioral--context-hygiene-json-marshaling.md` — JSON contract as the substrate of structural compliance.
- `patterns/prd-taskmaster--organizational--tool-routing-by-determinism.md` — The AI-judgment / script-mechanics separation.
- `patterns/prd-taskmaster--organizational--context-injection-preflight-and-claude-md.md` — The two-level injection that operationalizes the bifurcation: preflight envelope (structural) + CLAUDE.md template (persuasive).
- `patterns/prd-taskmaster--economic--codification-context-budget-trade.md` — The compression that revealed the structural commitment.

### Interceptions Explained
- `interceptions/prd-taskmaster--priority-override--script-json-as-source-of-truth.md` — Canonical structural-compliance instrument (note: this entry already records the codification diff as the framework's compliance-theory shift).
- `interceptions/prd-taskmaster--behavioral-guardrail--no-proceeding-without-taskmaster.md` — Hard structural gate.
- `interceptions/prd-taskmaster--behavioral-guardrail--never-skip-tests-stop-words.md` — The persuasion-side counterpart, in CLAUDE.md.template.
- `interceptions/prd-taskmaster--behavioral-guardrail--never-do-eight-item-list.md` — Persuasion-side, in template.
- `interceptions/prd-taskmaster--behavioral-guardrail--preserve-existing-claude-md.md` — The Glob pre-check that makes persuasion-injection idempotent.

## Explanatory Power

### What This Theory Predicts
- The framework's own SKILL body should contain almost no MANDATORY/NEVER/CAPS emphasis after codification. **Confirmed**: 0 occurrences of `**CRITICAL**` or `**FIRST ACTION**` in v3.0 SKILL.md vs. 4+1 in v2.0.
- The CLAUDE.md.template should remain rich in persuasion language because the framework cannot deploy structural enforcement after the skill exits. **Confirmed**: MANDATORY, Never Do, STOP-words all present.
- The framework should add deterministic gates (script-routed) rather than additional emphatic prose when introducing new constraints. **Confirmed**: each new feature in v3.0 (vague regex, validation grading, USER-TEST insertion, crash detection) was added as a script subcommand, not as new SKILL prose.
- The framework should NOT enforce TDD via script gates (because the host environment may not have a test runner to introspect) — leaving TDD as a CLAUDE.md persuasion. **Confirmed**: `script.py` has zero TDD-related subcommands.

### Predictions Confirmed
The codification artifact is the strongest empirical confirmation: 37 KB → 9.6 KB compression, with all measured persuasion markers dropped from the SKILL body and preserved in the template.

### Predictions Not Yet Tested
**Falsifiable prediction**: a future v4.0 will *not* migrate the CLAUDE.md.template's persuasion language back into SKILL.md, because the authors believe the bifurcation is correct, not transitional. If a future version moves "MANDATORY: TDD" into SKILL.md prose, the bifurcation theory is falsified.

**Second falsifiable prediction**: if the framework adds an enforcement-side feature for the host project (e.g., a pre-commit hook generator), the new feature will be deployed as a *script* under `.taskmaster/scripts/` and *also* mentioned in the CLAUDE.md.template as a persuasion item — the bifurcation will be reproduced at every new control point.

**Third prediction**: if the host platform gains a hook-style enforcement primitive analogous to Claude Code's settings.json hooks, the framework will *migrate* TDD enforcement out of CLAUDE.md persuasion into structural hooks. The persuasion is a fallback for the absence of structure; if structure becomes available, persuasion will recede.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | strongly structure-based for skill; persuasion-based for output (bifurcated) | v2→v3 codification removed all CRITICAL/FIRST ACTION markers from SKILL; CLAUDE.md.template retains MANDATORY/STOP/Never-Do |
| Superpowers | strongly persuasion-based | "Parahuman persuasion engineering"; rationalization defenses are prose injunctions |
| Get-Shit-Done | strongly structure-based | Structural constraint engineering throughout |
| BMAD | center, layered psychological + structural | Both registers in equal weight |
| Spec Kit | moderately structure-based | Structural correction via templates and constraints |
| OpenSpec | strongly structure-based | Zod schemas + JSON contracts + DAG rules |
| Claude Code | hybrid with three registers | Pure structure + pure persuasion + "internalized persuasion" |

PRD-Taskmaster is uniquely interpretable as a *bifurcated* framework rather than a single-position framework. It is the only analyzed framework whose codification history provides a direct within-framework movement along the spectrum AND whose output artifact occupies a different position than its skill body.

## Interactions With Other Theories

- **Error Theory**: The bifurcation in compliance precisely mirrors the bifurcation in error theory. Architectural failures (vague spec) get structural compliance (regex gate). Psychological failures (test-skipping) get persuasive compliance (STOP-words). Each failure is met by its compliance counterpart.
- **Quality Theory**: Process-correct quality (the 13-check rubric) is structurally enforced; outcome-correct quality (blind-validator, USER-TEST) is mixed structural (USER-TEST as Taskmaster task node) + persuasive (CLAUDE.md "Mark task complete only when..."). The compliance theory's bifurcation predicts this hybrid quality compliance posture.
- **Specification Theory**: The formal-translation pipeline (discovery → PRD → JSON-validated handoff) is the structural compliance mechanism for specification. It would not work if the framework relied on persuasion.
- **Autonomy Theory**: Structural compliance enables the autonomy ladder — Full Autonomous mode is only safe because the JSON-routed gates and deterministic rules remain in force regardless of mode. Persuasion-based compliance would not survive Full Autonomous (the user's not watching).
- **Novelty Theory**: Structural compliance + uniform process = uniform treatment. A persuasion-only framework would more naturally adapt to novelty (different reasoning for different work).
- **Externalization Theory**: JSON-routed structural compliance IS prosthetic cognition. The script's JSON outputs externalize the agent's "should I proceed?" decision into the filesystem.
