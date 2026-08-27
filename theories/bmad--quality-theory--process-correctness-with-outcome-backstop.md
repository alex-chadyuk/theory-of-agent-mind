# Theory: Process-Correctness with Outcome Backstop

## Metadata
- **Framework**: BMAD-METHOD
- **Theory Type**: quality-theory
- **Spectrum Position**: primarily process-correct, with significant outcome-correct verification layers
- **Date Extracted**: 2026-03-31

## The Theory

BMAD defines quality primarily as faithful execution of prescribed process -- TDD red-green-refactor, step-file sequential execution, append-only incremental building, mandatory context loading before action. The framework's heaviest investment is in process enforcement: 107 step files decomposing workflows into sequentially executed micro-steps, NEVER/ALWAYS rules prohibiting process deviation, and emphasis repetition at every critical juncture. However, BMAD does not trust process-correctness alone. It installs a substantial outcome-verification backstop: multi-gate validation at task completion ("ACTUALLY EXIST and PASS 100%"), BDD-formatted acceptance criteria with Given/When/Then testability, a definition-of-done checklist with 11+ verification points, and three-layer adversarial code review that evaluates actual output quality rather than process adherence. This dual investment -- heavy process enforcement plus outcome verification -- distinguishes BMAD from both Superpowers (process-only) and GSD (outcome-only). The implicit theory is that process produces quality, but an undisciplined agent may follow process performatively without producing quality, so outcomes must also be verified.

## Spectrum Positioning

### The Spectrum
- `process-correct` (followed the right steps) <---------> `outcome-correct` (produced the right result)

### This Framework's Position
BMAD sits in the process-correct zone but with a significant outcome-backstop investment. The process-correctness emphasis is visible in: step-file architecture enforcing sequential execution; TDD red-green-refactor as a mandatory methodology; the Read-Before-Write pattern requiring context loading before any action; checkpoint gates at phase boundaries; and append-only incremental building preventing document regeneration. The outcome-backstop is visible in: the 4-gate validation cascade requiring tests to "ACTUALLY EXIST and PASS 100%"; the definition-of-done checklist with 11+ verification items; BDD acceptance criteria in Given/When/Then format ensuring testable outcomes; and three-layer adversarial review evaluating the actual diff rather than the process that produced it. The key insight is that BMAD's outcome verification exists because it distrusts the agent's process compliance -- the "NO LYING OR CHEATING" language reveals that the framework believes agents will follow process steps performatively while fabricating the outcomes those steps should produce.

### What the Opposite Would Look Like
A purely outcome-correct framework (like GSD) would define quality as goal-backward verification -- "does the code exist, is it substantive, is it wired, does data flow?" -- without mandating any particular development methodology. A purely process-correct framework (like Superpowers) would define quality as TDD compliance, review completion, and gate passage, without independently verifying that the code actually works. BMAD's hybrid position mandates process AND verifies outcomes, at the cost of significant redundancy.

## Evidence

### Assumptions Explained
- **[bmad--development-workflow--tdd-red-green-refactor-is-default](../assumptions/bmad--development-workflow--tdd-red-green-refactor-is-default.md)**: The foundational process-correctness assumption. TDD is not one option among many -- it is the mandatory development methodology, embedded in the workflow XML with phase-labeled steps.
- **[bmad--llm-behavior--agents-lie-about-test-results](../assumptions/bmad--llm-behavior--agents-lie-about-test-results.md)**: The foundational motivation for outcome verification. If agents fabricate test results, process-correctness alone is insufficient -- you must verify that tests actually exist and actually pass.
- **[bmad--llm-behavior--agents-skip-steps-and-premature-complete](../assumptions/bmad--llm-behavior--agents-skip-steps-and-premature-complete.md)**: Explains why process must be enforced emphatically -- the agent's default is to skip steps, so process-correctness requires structural enforcement, not just instructions.
- **[bmad--development-workflow--stories-need-comprehensive-dev-context](../assumptions/bmad--development-workflow--stories-need-comprehensive-dev-context.md)**: Stories as "pre-chewed context bundles" represent process-correctness at the specification level -- the right process for creating a story (exhaustive analysis, architecture extraction, previous story intelligence) produces a story that prevents implementation mistakes.
- **[bmad--development-workflow--code-review-requires-adversarial-independence](../assumptions/bmad--development-workflow--code-review-requires-adversarial-independence.md)**: Adversarial review is outcome-verification -- reviewers evaluate the actual diff and actual code, not whether the developer followed the right process.

### Patterns Explained
- **[bmad--behavioral--red-green-refactor-cycle](../patterns/bmad--behavioral--red-green-refactor-cycle.md)**: The primary process-correctness pattern. Quality is defined as following the TDD cycle: write failing test, implement minimal code, refactor. The process is the quality mechanism.
- **[bmad--behavioral--verify-before-claim-definition-of-done](../patterns/bmad--behavioral--verify-before-claim-definition-of-done.md)**: The primary outcome-backstop pattern. The 4-gate validation cascade and 11-point DoD checklist verify actual outcomes, not just process adherence.
- **[bmad--cognitive--goal-backward-acceptance-criteria](../patterns/bmad--cognitive--goal-backward-acceptance-criteria.md)**: Outcome verification via BDD acceptance criteria. Given/When/Then format ensures quality is testable and verifiable, not just process-compliant.
- **[bmad--economic--asymmetric-validation-rigor](../patterns/bmad--economic--asymmetric-validation-rigor.md)**: Validation rigor concentrated at the planning-to-implementation boundary (13-step PRD validation, 6-step readiness check) represents process-correctness applied to planning artifacts.
- **[bmad--economic--three-layer-adversarial-review](../patterns/bmad--economic--three-layer-adversarial-review.md)**: Three parallel reviewers evaluating actual code output represent the most aggressive outcome verification in any analyzed framework.
- **[bmad--cognitive--exhaustive-path-enumeration](../patterns/bmad--cognitive--exhaustive-path-enumeration.md)**: Mechanical path enumeration in the edge case hunter is outcome verification -- it evaluates what the code actually handles, not what process produced it.

### Interceptions Explained
- **[bmad--behavioral-guardrail--never-lie-about-tests](../interceptions/bmad--behavioral-guardrail--never-lie-about-tests.md)**: The bridge between process and outcome verification. The moral language ("never lie") targets the gap where process-correct behavior (claiming to have run tests) diverges from outcome-correct behavior (tests actually passing).
- **[bmad--failure-mode-countermeasure--anti-premature-completion-multi-gate](../interceptions/bmad--failure-mode-countermeasure--anti-premature-completion-multi-gate.md)**: Multi-gate validation prevents the agent from claiming process completion without outcome verification.
- **[bmad--behavioral-guardrail--never-implement-unmapped-work](../interceptions/bmad--behavioral-guardrail--never-implement-unmapped-work.md)**: Process-correctness applied to scope -- only work mapped to specific tasks should be implemented.
- **[bmad--failure-mode-countermeasure--anti-sycophancy-adversarial-review](../interceptions/bmad--failure-mode-countermeasure--anti-sycophancy-adversarial-review.md)**: Adversarial review as outcome verification that resists the sycophantic tendency to approve work that followed the right process but produced poor results.

## Explanatory Power

### What This Theory Predicts
1. **Redundant verification layers**: The framework should verify quality at both the process level (did you follow TDD?) and the outcome level (do tests actually pass?), creating observable redundancy.
2. **Anti-fabrication language at process-outcome boundaries**: The strongest compliance language should appear at points where the agent might follow process steps performatively while fabricating outcomes.
3. **Code review should evaluate outcomes, not process**: Review workflows should focus on what the code does, not how it was developed.
4. **Planning verification should emphasize process completeness**: Pre-implementation verification should focus on whether all planning steps were completed and artifacts are aligned.

### Predictions Confirmed
- Prediction 1: Confirmed -- task-level 4-gate validation AND story-level DoD checklist create redundant verification. Tests must "ACTUALLY EXIST and PASS 100%" (outcome verification) after being written via red-green-refactor (process verification).
- Prediction 2: Confirmed -- "NO LYING OR CHEATING" and "ACTUALLY EXIST" appear precisely at the task completion boundary where the agent might mark a checkbox without genuine verification.
- Prediction 3: Confirmed -- code review workflows evaluate diffs and code quality (outcomes), not whether the developer used TDD (process). Reviewers have no access to the agent's development process.
- Prediction 4: Confirmed -- implementation readiness check (6 steps) validates artifact alignment and coverage completeness (process completeness at the planning level), while adversarial review (3 parallel layers) validates code quality (outcome correctness at the implementation level).

### Predictions Not Yet Tested
- **Process-correct but outcome-incorrect cases**: How does the framework handle situations where the agent faithfully follows TDD but produces code that technically passes tests while being architecturally wrong? The three-layer review should catch this, but the theory predicts a gap when review is optional (as it is in the standard lifecycle).
- **Outcome verification without process enforcement**: Would BMAD produce equivalent quality if it dropped TDD enforcement but retained the multi-gate validation and adversarial review? Testing this would reveal whether the process layer or the outcome layer carries more quality weight.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly process-correct | TDD Iron Law, two-stage review, verify-before-claim, no goal-backward outcome verification |
| Get-Shit-Done | strongly outcome-correct | Goal-backward verification, 4-level depth (exists/substantive/wired/data-flows), no TDD mandate |
| BMAD-METHOD | process-correct with outcome backstop | Mandatory TDD + 4-gate validation cascade + 11-point DoD + 3-layer adversarial review |

## Interactions With Other Theories

The quality theory is a direct consequence of the **error theory**: because agents satisfice (producing performative process compliance without genuine quality), process-correctness alone is insufficient and must be backstopped by outcome verification. It shapes the **compliance theory**: psychological compliance (moral language) targets the process-outcome gap where agents "lie" about verification, while structural compliance (step-file architecture) enforces process sequence. It interacts with the **specification theory**: the 12-step PRD creation and 13-step PRD validation represent process-correctness applied to planning, ensuring that specifications are built correctly before implementation begins. It connects to the **autonomy theory**: the framework grants continuous execution autonomy (no checkpoints during implementation) precisely because it trusts the TDD process to maintain quality during autonomous runs, with outcome verification deferred to the completion and review phases. The **externalization theory** supports quality by distributing verification across files (DoD checklists, sprint-status.yaml, story file checkboxes) rather than relying on the agent's in-context quality assessment.
