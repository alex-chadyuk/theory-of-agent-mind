# Theory: Goal-Backward Outcome Verification

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: quality-theory
- **Spectrum Position**: strongly outcome-correct
- **Date Extracted**: 2026-03-31

## The Theory

GSD defines quality as achieving the intended outcome, not as following the correct process. The central quality mechanism is goal-backward verification: start from what must be TRUE for the goal to be achieved, then verify each layer backward through the artifact chain (truths -> artifacts -> wiring -> data flows). This is explicitly contrasted with task-forward verification ("did the agent complete its task list?"), which GSD considers unreliable because an agent can complete every task and still produce non-functional output. The framework does not invest in process-correctness markers (TDD iron law, mandatory code reviews, style enforcement) as primary quality indicators. Instead, it invests in outcome-correctness markers: does the code exist, is it substantive, is it wired, does data actually flow? The 4-level verification depth (exists -> substantive -> wired -> data-flows) is the operational definition of quality, and each level catches a class of failure that the previous level misses.

## Spectrum Positioning

### The Spectrum
Quality theories range from process-correct to outcome-correct:
- `process-correct` <-------------> `outcome-correct`

### This Framework's Position
GSD sits at the strongly outcome-correct end. Its quality mechanisms focus on verifying results rather than enforcing process:
- **Goal-backward verification**: "What must be TRUE?" not "What steps were followed?" The verification process derives observable truths from goals and checks them against actual codebase state.
- **4-level artifact depth**: The quality ladder (exists -> substantive -> wired -> data-flows) measures output completeness at progressively deeper levels, all focused on what the output IS rather than how it was produced.
- **Stub detection (35+ patterns)**: Quality is measured by the absence of known-bad output patterns (TODO, placeholder, stub markers). This is an outcome test, not a process test.
- **Selective TDD**: GSD does not mandate TDD universally. The TDD detection heuristic ("Can you write expect(fn(input)).toBe(output)?") determines whether TDD is appropriate for each task. TDD is a tool for achieving outcome correctness, not a required process step.
- **Plan-checker Dimension 6**: The plan-checker evaluates must-haves derivation quality -- whether the plan's success criteria will actually detect goal achievement, not whether the plan follows a prescribed methodology.
- **Verification agent independence**: The verifier is a separate agent with fresh context and an explicit distrust of summary claims. It verifies outcomes, not process.

### What the Opposite Would Look Like
A process-correct quality theory would define quality by adherence to prescribed methodology. It would mandate TDD for all code without exception ("TDD Iron Law"), require code reviews at every stage, enforce style guides, and measure quality by process compliance metrics (test coverage, review completion, linting pass rate). The framework would treat process compliance as a reliable proxy for outcome quality -- if you follow the right process, the right outcome follows. The Superpowers framework exemplifies this with its universal TDD mandate, two-stage review system, and process-based quality gates.

## Evidence

### Assumptions Explained
- **agents-produce-stubs** (`assumptions/get-shit-done--llm-behavior--agents-produce-stubs.md`): The assumption that agents default to stub production motivates outcome-focused verification. Process compliance (the agent followed instructions) does not prevent stubs; outcome verification (the code is substantive and wired) does.
- **summaries-cannot-be-trusted** (`assumptions/get-shit-done--llm-behavior--summaries-cannot-be-trusted.md`): Agent self-reports of quality ("Implementation complete") are unreliable. Quality must be independently verified by examining outcomes, not by trusting process claims.
- **verification-at-every-gate** (`assumptions/get-shit-done--development-workflow--verification-at-every-gate.md`): Every phase transition includes outcome verification. The gates check results, not process compliance.
- **context-rot-degrades-output** (`assumptions/get-shit-done--llm-behavior--context-rot-degrades-output.md`): Context rot degrades output quality regardless of how diligently the agent follows process. This makes outcome verification essential -- a process-perfect agent in a rotted context still produces bad output.
- **spec-driven-over-ad-hoc** (`assumptions/get-shit-done--development-workflow--spec-driven-over-ad-hoc.md`): Specifications define expected outcomes (must-haves, observable truths), enabling outcome verification. But the spec is a means to measurable outcomes, not a process requirement for its own sake.

### Patterns Explained
- **goal-backward-verification** (`patterns/get-shit-done--cognitive--goal-backward-verification.md`): The core quality mechanism. Derives what must be TRUE from the goal, then verifies each layer. This is pure outcome reasoning -- it starts from the desired end state and works backward.
- **four-level-verification-depth** (`patterns/get-shit-done--cognitive--four-level-verification-depth.md`): The 4-level quality ladder (exists -> substantive -> wired -> data-flows) measures outcome completeness at progressively deeper levels. Each level catches failures the previous level misses: a file that exists but is a stub, a file that is substantive but not imported anywhere, a file that is imported but whose data connections are broken.
- **tdd-detection-heuristic** (`patterns/get-shit-done--cognitive--tdd-detection-heuristic.md`): TDD is applied selectively based on whether it serves outcome verification for the specific task type. This pragmatic treatment confirms that TDD is a quality tool, not a quality definition.
- **gap-closure-cycle** (`patterns/get-shit-done--organizational--gap-closure-cycle.md`): When verification finds gaps between expected and actual outcomes, the gap closure cycle (verify -> diagnose -> re-plan -> re-execute -> re-verify) iterates until outcomes match expectations. The cycle is driven by outcome gaps, not process gaps.
- **revision-as-surgery** (`patterns/get-shit-done--cognitive--revision-as-surgery.md`): Revisions are targeted at specific outcome failures rather than broad process improvements. The "surgery" metaphor emphasizes precision: fix exactly what is broken in the outcome, nothing more.
- **plan-check-replan-loop** (`patterns/get-shit-done--organizational--plan-check-replan-loop.md`): Plans are evaluated on whether they will achieve the goal (outcome prediction), not on whether they follow a prescribed methodology (process compliance).

### Interceptions Explained
- **stub-detection-patterns** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): 35+ grep patterns detect specific outcome failures (stubs, placeholders, TODOs, empty implementations). This is automated outcome verification at scale.
- **four-level-anti-stub-defense** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): The 4-level defense ensures that "exists" is not conflated with "works." Each level adds a deeper outcome check.
- **plan-quality-dimensions** (`interceptions/get-shit-done--attention-director--must-haves-forced-derivation.md`): The plan-checker's quality dimensions evaluate whether plans will produce correct outcomes, including must-haves derivation (Dimension 6) which specifically evaluates whether the plan's success criteria are outcome-shaped.
- **nyquist-rule-testability-check** (`interceptions/get-shit-done--attention-director--nyquist-rule-automated-verification.md`): The Nyquist Rule requires automated tests at twice the frequency of expected changes. This is an outcome verification investment rule -- not a process mandate for TDD, but a testability threshold that ensures verification density matches change density.
- **checkpoint-gate-system** (`interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md`): Gates verify outcomes at phase boundaries. The 90% human-verify checkpoints exist specifically to catch outcome failures before they propagate to the next phase.

## Explanatory Power

### What This Theory Predicts
1. **Selective TDD, not universal TDD**: If quality is outcome-correct, TDD is a tool applied where it serves outcome verification, not a universal process requirement. *Confirmed* (TDD detection heuristic).
2. **Separate verifier agent**: If quality is outcome-correct, verification must be independent -- the builder cannot self-verify because builder and verifier have different optimizations (completion vs. correctness). *Confirmed* (gsd-verifier.md is separate from executor).
3. **Multi-level verification**: If quality is outcome-correct, a single verification check ("does it exist?") is insufficient. The framework should invest in progressively deeper outcome checks. *Confirmed* (4-level depth: exists -> substantive -> wired -> data-flows).
4. **Output-focused interceptions**: The framework's interceptions should target output quality (stubs, placeholders, broken wiring) rather than process compliance (skipped steps, missed reviews). *Confirmed* (35+ stub detection patterns vs. zero process compliance checks).
5. **Iterative gap closure**: When outcomes are wrong, the framework should iterate on the outcome gap specifically rather than restarting the entire process. *Confirmed* (gap closure cycle, revision-as-surgery).

### Predictions Confirmed
- TDD is selective, applied via detection heuristic, not mandated universally (prediction 1).
- Separate verifier agent with explicit distrust of builder's summary (prediction 2).
- 4-level verification depth catches progressively subtler outcome failures (prediction 3).
- 35+ stub detection patterns focus on output quality; no process compliance auditing (prediction 4).
- Gap closure cycle iterates on specific outcome gaps; revision-as-surgery targets specific failures (prediction 5).

### Predictions Not Yet Tested
- **Late-stage outcome failure rate**: An outcome-correct framework should catch failures that a process-correct framework misses (stubs that pass all process gates). Conversely, it may miss process failures that a process-correct framework catches (sloppy code that happens to work). Comparative failure analysis would test this.
- **Quality under ambiguous goals**: Outcome verification requires clear goals to verify against. When goals are ambiguous, an outcome-correct framework may produce "correct" output that does not match unstated user intent. A process-correct framework may perform better here because the process itself surfaces ambiguity.
- **Verification cost vs. prevention cost**: GSD invests heavily in verification (separate agent, 4 levels, 35+ patterns). A process-correct framework invests in prevention (TDD catches bugs before they are committed). The relative cost-effectiveness of prevention vs. verification is an open empirical question.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly outcome-correct | Goal-backward verification, 4-level artifact depth, selective TDD, stub detection patterns, separate verifier agent |
| Superpowers | Process-correct | TDD Iron Law (universal), two-stage review, process compliance gates, style enforcement |

## Interactions With Other Theories

- **Error theory**: The architectural error theory (context rot) makes outcome verification essential. A process-perfect agent suffering context rot will follow every step correctly and still produce degraded output. Only outcome verification catches this failure mode.
- **Compliance theory**: Structural compliance produces verifiable artifacts. The quality theory trusts structural compliance to create the conditions for correct outcomes, then verifies the outcomes independently.
- **Specification theory**: Dream-to-spec collaborative discovery produces outcome-shaped specifications (must-haves, observable truths) that serve as verification criteria. The specification theory shapes WHAT is verified; the quality theory shapes HOW it is verified.
- **Autonomy theory**: Graduated autonomy depends on outcome verification. Agents are granted autonomy (deviation rules 1-3) precisely because outcome verification will catch mistakes. Without reliable outcome verification, the autonomy gradient would collapse to constant oversight.
- **Externalization theory**: VERIFICATION.md externalizes the verification state, making quality assessment persistent across agent boundaries. The prosthetic cognition architecture enables the quality theory by ensuring verification results survive context resets.
- **Novelty theory**: Novel tasks get deeper research (Standard/Deep discovery levels), which produces better-specified goals, which enables more precise outcome verification. The novelty theory feeds into the quality theory by determining how much effort goes into defining what "correct" means.
