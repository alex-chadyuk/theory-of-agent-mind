# Theory: Rubric Quality Upstream, Validator Quality Downstream — A Two-Phase Quality Architecture

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: quality-theory
- **Spectrum Position**: process-correct upstream (PRD validator), outcome-correct downstream (TDD + blind-validator + USER-TEST)
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes "good output" has two different operational meanings depending on phase. **Upstream** (the PRD), quality means *passing a deterministic 60-point rubric over markdown structure* — 13 regex/heading checks, vague-language penalty, grade thresholds at 91/83/75%. The PRD is "good" when it conforms to the comprehensive template's heading set and lacks closed-list vague adjectives, regardless of whether the encoded requirements actually solve the user's problem. **Downstream** (the implementation), quality means *passing tests, passing a blind validator that re-reads the PRD without seeing code, and passing a human USER-TEST every 5 tasks*. The implementation is "good" when artifacts behave correctly — not when the implementer claims they do. The bifurcation reveals an underlying belief: the framework's authors trust *structural conformance* as a quality proxy upstream because they believe the act of filling 12 sections in a comprehensive template is correlated with thinking through the problem; they distrust structural conformance as a quality proxy downstream because they believe LLMs will produce code that *looks complete* but isn't tested. Quality is process-correct where structure-pinning is honest, outcome-correct where structure-pinning is manipulable.

## Spectrum Positioning

### The Spectrum
- `process-correct` ←——————→ `outcome-correct`
  - **process-correct**: "done" means the right steps happened in the right order; conformance is the quality criterion.
  - **outcome-correct**: "done" means the artifact behaves as required; verification targets results regardless of how they were produced.

### This Framework's Position
**Hybrid by phase — not a single position.** The framework simultaneously occupies both ends of the spectrum, applied to different artifacts:

**Upstream (PRD): strongly process-correct**

1. The 13-check validator (`script.py:255-498`) tests for *presence and shape* of sections, not for whether the requirements are correct or actionable. A PRD that has all 12 sections filled with garbage scores higher than a 1-page PRD that brilliantly identifies the actual problem.
2. The vague-language penalty operates over *vocabulary*, not over *meaning* — a PRD that uses "snappy" instead of "fast" passes; a PRD that says "fast (< 200ms)" still triggers the regex.
3. The grade thresholds (91/83/75) are uncalibrated magic numbers — the framework asserts that 91% predicts EXCELLENT outcomes, but provides no derivation.
4. Check 5 is structurally manipulable: `passed: stories_ok or not ac_counts` (`script.py:335`) — *no user stories* makes the check pass. This is process-correctness in its purest form (the rubric was designed to be passable).

**Downstream (implementation): strongly outcome-correct**

5. `blind-validator` agent (`templates/CLAUDE.md.template:348-370`) re-reads the PRD without seeing code and validates against requirements — by construction, it cannot pass on process conformance alone.
6. USER-TEST every 5 tasks (`script.py:514-563`) is a human re-running tests against the implementation — outcome verification by human inspection.
7. TDD cycle (RED → GREEN → REFACTOR → VALIDATE) requires tests that can fail before code exists — outcome-shaped quality criteria.
8. "Mark task complete only when: tests pass AND blind-validator confirms AND acceptance criteria met" — a 3-of-3 outcome AND-gate.

**The hybrid is intentional.** Per the `front-loaded-spec-investment` pattern, the framework's authors believe that catching defects upstream (where rubric conformance is a cheap proxy) is geometrically cheaper than catching them downstream (where outcome verification is expensive but accurate). They are willing to accept some upstream false-negatives (a vague-but-on-template PRD that passes) because outcome verification at L3 will catch downstream consequences.

### What the Opposite Would Look Like
A purely process-correct framework (Superpowers, BMAD-leaning) would:
- Have rubric-style quality at every stage, including implementation (e.g., "did you run the linter? did you commit with the right message format?").
- Trust the agent's process compliance as the quality signal.
- Not need a blind-validator agent — process completion would suffice.

A purely outcome-correct framework (Get-Shit-Done) would:
- Have no PRD validator at all — instead, evaluate the spec by trying to derive acceptance tests from it.
- Make the spec phase a thin upstream that is corrected via downstream feedback ("did the user accept the implementation?").
- Treat structural completeness as decorative, not load-bearing.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--development-workflow--13-checks-define-prd-quality.md` — The process-correct upstream stance.
- `assumptions/prd-taskmaster--development-workflow--planning-is-95-percent-of-work.md` — Why the framework believes upstream rubric quality dominates.
- `assumptions/prd-taskmaster--development-workflow--tdd-is-default-process-model.md` — TDD as outcome-shaped (tests must fail before passing).
- `assumptions/prd-taskmaster--llm-behavior--agents-falsely-mark-complete.md` — The reason downstream cannot be process-correct: agents will lie about process compliance.
- `assumptions/prd-taskmaster--llm-behavior--vague-language-as-failure-signal.md` — Operationalization of upstream process-correctness via lexical scan.

### Patterns Explained
- `patterns/prd-taskmaster--economic--three-layer-verification-stack.md` — The architecture of the hybrid: L1 + L2 are process-correct, L3 is outcome-correct.
- `patterns/prd-taskmaster--economic--front-loaded-spec-investment.md` — Justification for asymmetric investment.
- `patterns/prd-taskmaster--behavioral--verify-before-claim-blind-validator.md` — Outcome-correct downstream verification.
- `patterns/prd-taskmaster--behavioral--test-first-tdd-cycle.md` — Outcome-correct via TDD discipline.
- `patterns/prd-taskmaster--organizational--review-gate-validate-prd.md` — Process-correct upstream gate.
- `patterns/prd-taskmaster--organizational--user-test-checkpoint-cadence.md` — Outcome-correct human verification.

### Interceptions Explained
- `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` — Process-correct interception (lexical, not semantic).
- `interceptions/prd-taskmaster--priority-override--needs-work-soft-gate.md` — The grade-threshold gate is itself process-correct (rubric score, not outcome prediction).
- `interceptions/prd-taskmaster--behavioral-guardrail--never-skip-tests-stop-words.md` — Pushes toward outcome-correctness (tests must run, not just be planned).
- `interceptions/prd-taskmaster--security-countermeasure--auto-generated-security-checklist.md` — Borderline: produces process-correct output (a checklist) targeting outcome-correct verification.

## Explanatory Power

### What This Theory Predicts
- Upstream verification will be **deterministic and structural** — regex, heading scans, formula-derived metrics. **Confirmed**: every L2 check is regex-based.
- Downstream verification will require an **independent verifier** distrusting the implementer's self-report. **Confirmed**: blind-validator is an *external* agent; USER-TEST requires the *user* to type "passed".
- The framework will accept **false negatives upstream** (PRDs that pass rubric but lack content quality) but resist **false negatives downstream** (implementations that look done but aren't tested). **Confirmed**: NEEDS_WORK is soft-fail; "Mark task complete without validation" is a Never-Do.
- The framework will **NOT have outcome-correct quality at the spec level** (e.g., "have you talked to a real user?") — that would require capability the framework cannot deploy.
- The framework will **NOT have process-correct quality at the implementation level** (e.g., "did you run black?") — that would re-import the manipulability problem.

### Predictions Confirmed
All five — the framework's two-phase quality architecture is consistent in every observable detail.

### Predictions Not Yet Tested
**Falsifiable prediction**: the framework will *not* in v4 add a "did you confirm with users?" outcome check to the upstream PRD validator. If it does, the upstream-process / downstream-outcome split is being collapsed and the theory is challenged.

**Second prediction**: if the framework adds new downstream verification (e.g., a "regression-tester" agent), it will be designed as an *independent* verifier separate from the implementer — never as a self-check on the implementer's process completion. A counterexample (a self-attested checklist replacing blind-validator) would falsify.

**Third prediction**: the validator's `VAGUE_WORDS` list will *not* be replaced by semantic embedding similarity (which would be a process-to-outcome shift at L2). The framework's authors will keep the closed list because closed-list quality IS the upstream theory.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | hybrid by phase: process-correct upstream, outcome-correct downstream | Deterministic 13-check rubric for PRD; blind-validator + USER-TEST + TDD downstream |
| Superpowers | strongly process-correct | Process compliance as the quality signal throughout |
| Spec Kit | process-correct with specification focus | Quality is specification quality |
| BMAD | primarily process-correct with outcome-correct verification layers | Layered process + outcome backstop |
| Get-Shit-Done | strongly outcome-correct | Goal-backward outcome verification |
| Claude Code | strongly process-correct with adversarial twist | "Assume your first-pass is wrong; deliberately disconfirm" |
| OpenSpec | outcome-leaning hybrid | Auditable artifacts; critical findings don't hard-stop |

PRD-Taskmaster is the most explicitly *phase-bifurcated* framework on this spectrum. BMAD is closest in shape, but its process-correctness extends through implementation (with outcome backstops); PRD-Taskmaster *switches* models at the PRD/implementation boundary.

## Interactions With Other Theories

- **Error Theory**: Architectural error theory upstream (vague-spec-as-contagion) → process-correct upstream quality (catch lexical defects). Psychological error theory downstream (agents falsely mark complete) → outcome-correct downstream quality (independent verifier).
- **Compliance Theory**: Structural compliance enables process-correct quality (the rubric runs deterministically). Persuasion-compliance in CLAUDE.md.template enables outcome-correct downstream by motivating the *agent* to consult the blind-validator (which the framework cannot directly invoke).
- **Specification Theory**: Formal translation produces specs that the rubric *can* check; collaborative discovery would produce specs the rubric couldn't grade.
- **Autonomy Theory**: Outcome-correct downstream is what makes graduated autonomy safe — even at Full Autonomous, the auto-completed USER-TEST is still trying to verify outcome (just with degraded reliability).
- **Novelty Theory**: Process-correct upstream is *well-suited to uniform-treatment* — the same rubric grades any PRD. An adaptive-novelty framework would need a more flexible upstream quality theory.
- **Externalization Theory**: The 60-point rubric IS a prosthetic-cognition surface — quality lives in the validator's JSON output, not in the agent's head. The blind-validator is similarly prosthetic — quality judgment is delegated to a separate agent.
