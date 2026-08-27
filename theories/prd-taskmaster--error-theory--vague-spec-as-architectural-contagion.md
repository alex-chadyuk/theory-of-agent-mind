# Theory: Vague Specifications as Architectural Contagion (with Test-Skipping as Secondary Psychological Threat)

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: error-theory
- **Spectrum Position**: strongly architectural with a notable psychological secondary
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes the dominant cause of agent failure is *content-shaped*: an under-specified, vague PRD geometrically amplifies its defects through Taskmaster's parse → expand → implement chain, so that a single ambiguous adjective in the spec produces a cascade of unmeasurable tasks, untestable acceptance criteria, and "done by inspection" implementations downstream. Failure is treated as a property of the *artifact*, not of the *agent's psychology*. The framework's secondary fear — that the implementing agent will skip tests, mark tasks complete prematurely, and rationalize ("to move faster", "add tests later") — is psychological in shape, but it is intentionally walled off into the *generated* `CLAUDE.md.template` rather than the framework's own SKILL body. The framework therefore holds a bifurcated error theory: architectural contagion is the central threat that the *skill* exists to prevent; psychological corner-cutting is a derivative threat the *host project's CLAUDE.md* is left to manage.

## Spectrum Positioning

### The Spectrum
- `psychological` ←——————→ `architectural`
  - **psychological**: failure originates in the agent's motivated reasoning, rationalization, sycophancy, premature closure, identity-defense.
  - **architectural**: failure originates in context degradation, cascade effects, state corruption, unbounded resource consumption, and content-shaped defects in artifacts.

### This Framework's Position
**Strongly architectural with a clearly retained psychological secondary.** Evidence:

1. The single most-elaborated countermeasure in the codebase is the **vague-language regex** (`script.py:95-105, 451-467`) — a closed list of 15 adjectives + an optional modal-prefix regex, with up to a 5-point score penalty. This targets a property of *the document*, not a property of *the agent*.
2. The validator (`script.py:255-498`) grades 13 deterministic checks over markdown structure — it has zero introspection into agent state, agent reasoning, or agent intent.
3. The 4-mode autonomy ladder relies on *artifact-as-truth* (USER-TEST tasks reified as Taskmaster nodes with `dependencies: [str(end)]`) rather than agent-as-truth. The framework structurally blocks downstream tasks rather than psychologically discouraging the agent.
4. The crash-recovery model (`assumptions/...crashes-are-resumable...`) treats crashes as routine *environmental* events; recovery is JSON-state-driven. There is no psychological framing of the crash ("the agent panicked").
5. Cascade is bounded *time-shaped* (every 5 tasks → USER-TEST), not *severity-shaped* (no "after N failures, halt"). This is an architectural circuit-breaker calibration.

The psychological secondary, however, is unmistakable in `CLAUDE.md.template`:

6. The "If you catch yourself: → STOP" stop-words target named rationalizations ("to move faster", "add tests later") — pure psychological self-monitoring, in the Superpowers register.
7. The "Mark task complete without validation" Never-Do entry pre-quotes the agent's likely failure mode (premature completion / motivated reasoning), then routes around it with a separate `blind-validator` agent — the framework distrusts the implementer's self-assessment.

The bifurcation is structural: the framework's own SKILL.md (architectural compliance) vs. the host project's CLAUDE.md.template (psychological compliance). See the Compliance Theory entry for why this split matters.

### What the Opposite Would Look Like
A purely psychological-error-theory framework (e.g., Superpowers) would:
- Have no regex over PRD content; instead, prompt the agent with "are you confident this requirement is testable?" self-checks.
- Treat vagueness as a *temptation* to be resisted rather than a *defect* to be detected.
- Substitute persona-based dialog ("the PM-agent disagrees with your phrasing") for deterministic scoring.
- Locate the primary defense at the agent's reasoning layer (think-aloud, rationalization-flagging) rather than at the artifact layer.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--llm-behavior--vague-language-as-failure-signal.md` — The framework's flagship architectural assumption: spec ambiguity is the primary failure mode, detectable lexically.
- `assumptions/prd-taskmaster--threat-model--cascade-bounded-by-checkpoint-not-failure-count.md` — Cascade is time-shaped (architectural calibration), not severity-shaped (psychological judgment).
- `assumptions/prd-taskmaster--threat-model--crashes-are-resumable-environment-failures.md` — Crashes are environmental architecture problems, not agent failures.
- `assumptions/prd-taskmaster--llm-behavior--agents-falsely-mark-complete.md` — The retained psychological assumption (premature completion → blind-validator gate).
- `assumptions/prd-taskmaster--llm-behavior--agent-skips-tests-without-emphasis.md` — The retained psychological assumption (test-skipping → CLAUDE.md stop-words).
- `assumptions/prd-taskmaster--threat-model--rollback-with-backup-branch-is-sufficient-recovery.md` — Bad work is recoverable architecturally (git checkpoints), not via agent re-judgement.

### Patterns Explained
- `patterns/prd-taskmaster--economic--three-layer-verification-stack.md` — Layers L1 and L2 target architectural defects; L3 (blind-validator + USER-TEST) targets psychological premature completion. Defense in depth across the bifurcation.
- `patterns/prd-taskmaster--organizational--review-gate-validate-prd.md` — Validator is purely structural; the gate is the artifact, not the agent.
- `patterns/prd-taskmaster--organizational--user-test-checkpoint-cadence.md` — Periodic recovery is mechanical/architectural rather than triggered by agent self-report.

### Interceptions Explained
- `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` — *The* canonical artifact-shaped interception.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker.md` — Architectural cascade containment.
- `interceptions/prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection.md` — Architectural environment-failure recovery.
- `interceptions/prd-taskmaster--behavioral-guardrail--never-skip-tests-stop-words.md` — The retained psychological interception (in `CLAUDE.md.template`).

## Explanatory Power

### What This Theory Predicts
Given an architectural-with-psychological-secondary error theory, we should predict:
- A heavy investment in **content-shaped** verification (regex, structural checks, JSON-routed state). Confirmed: `cmd_validate_prd`.
- **No** investment in agent-psychology probes during the framework's own pipeline (no reflection prompts, no "are you sure?" challenges in SKILL.md). Confirmed: SKILL.md v3.0 contains zero such prompts.
- Psychological language **clustered in the output artifact** (CLAUDE.md.template), not in the framework's own body. Confirmed: 4× MANDATORY/STOP/Never-Do stacks in template, 0 in SKILL.md v3.0.
- Cascade defenses calibrated by **time/cadence**, not by **failure severity**. Confirmed: every-5-tasks USER-TEST cadence is the universal circuit-breaker.

### Predictions Confirmed
All four — see the codification artifact (4 `**CRITICAL**` markers in v2.0 → 0 in v3.0): the framework actively *removed* the psychological-style emphasis from its own SKILL body while preserving it verbatim in the template.

### Predictions Not Yet Tested
**Falsifiable prediction**: if the framework's authors author a v4.0, the validator's `VAGUE_WORDS` list will *grow* (more architectural detection) before any reasoning-layer probe is added to SKILL.md. The framework will solve the next perceived failure mode by adding another deterministic check, not by adding agent self-questioning. A counterexample (e.g., a v4 SKILL.md containing "If you catch yourself writing a vague requirement → STOP") would falsify this theory.

**Second prediction**: the bifurcation will be *preserved* — psychological language will continue to live in the template, not migrate into SKILL.md. The framework's authors believe the SKILL/template split is the right division of labor.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | strongly architectural with psychological secondary | 15-word vague regex; deterministic 13-check validator; CLAUDE.md.template hosts the psychological language |
| Superpowers | strongly psychological | Rationalization-as-primary-threat; STOP-words and self-monitoring throughout |
| Get-Shit-Done | strongly architectural | Context-rot framing; structural defenses |
| BMAD | center-psychological tilting architectural | Undisciplined execution as threat; layered structural + psychological defenses |
| Spec Kit | moderate cognitive (between psychological and architectural) | Cognitive-quality failure framing |
| Claude Code | genuinely hybrid | Strong psychological on verification; strong architectural on security |
| OpenSpec | moderate architectural | State cascade and presumption; CLI-emitted ground truth |

PRD-Taskmaster sits very close to Get-Shit-Done on the architectural end, but with an interesting twist: it is the only analyzed framework that *explicitly bifurcates* its error theory between the framework body (architectural) and the framework output (psychological). This is empirically visible in the v2→v3 codification diff.

## Interactions With Other Theories

- **Compliance Theory**: The architectural error theory predicts and is predicted by the structure-based compliance theory — if failures are content-shaped, then the compliance mechanism is *content checking* (regex, JSON routing) rather than persuasion. The bifurcation in error theory perfectly mirrors the bifurcation in compliance theory (structural for the skill itself, persuasion for the host project).
- **Quality Theory**: Architectural error theory directly produces process-correct upstream quality (graded structurally) and outcome-correct downstream quality (USER-TEST, blind-validator) — failures upstream are content failures, failures downstream are behavioral failures, so verification targets shift accordingly.
- **Specification Theory**: Vague-spec-as-contagion is the operational link between error theory and specification theory; specs MUST be formally translated because vague intent produces architectural cascade.
- **Autonomy Theory**: Cascade-bounded-by-checkpoint (architectural calibration) IS the autonomy-floor mechanism. Time-shaped circuit-breakers naturally produce graduated-autonomy with hardcoded floors.
- **Novelty Theory**: Uniform-treatment is consistent with architectural error theory: if failures are content-shaped, the same content checks work across novelty levels. A psychological error theory would more naturally branch by novelty (more reflection on novel work).
- **Externalization Theory**: Architectural error theory motivates prosthetic cognition — if state corruption is the threat, externalize state into JSON files where it can be validated. State files are forensic surfaces.
