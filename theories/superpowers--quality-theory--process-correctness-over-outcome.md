# Theory: Process-Correctness Over Outcome

## Metadata
- **Framework**: superpowers
- **Theory Type**: quality-theory
- **Spectrum Position**: strongly process-correct
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers defines quality as faithful execution of a prescribed process rather than achievement of a desired outcome. Its implicit belief is that an agent that follows the correct steps will produce correct results, but an agent that chases outcomes directly will cut corners, rationalize shortcuts, and produce superficially correct but fundamentally flawed work. This explains the framework's heavy investment in process enforcement (TDD Iron Law, two-stage review with mandated ordering, verification-before-claim) and its relative underinvestment in outcome measurement (no goal-backward verification, no functional acceptance criteria, no outcome-based success metrics). The theory of quality is inseparable from the theory of error: because the agent rationalizes, you cannot trust its judgment about outcomes, so you must instead verify that it followed a process known to produce good outcomes.

## Spectrum Positioning

### The Spectrum
The quality-theory spectrum runs from process-correctness to outcome-correctness as the definition of "good work."
- `process-correct` (followed the right steps — TDD, reviews, checklists) <————————> `outcome-correct` (produced the right result — goal-backward verification, functional tests)

### This Framework's Position
Superpowers sits at the strongly process-correct end. The TDD Iron Law mandates that no code may be written without a failing test first — this is a process requirement, not an outcome requirement (it does not ask "does the code work?" but "did you write the test first?"). The two-stage review checks specification compliance before code quality, mandating that ordering — another process constraint. The verify-before-claim pattern requires evidence of verification process, not evidence of outcome correctness. The framework's "definition of done" is implicitly "all process steps completed and verified," not "user goal achieved."

### What the Opposite Would Look Like
An outcome-correct framework would define success as achieving the user's goal, verified through functional tests, user acceptance, and goal-backward reasoning. It would allow any process that produces correct results — if the agent can write correct code without TDD, that is acceptable. It would verify outcomes (does this feature work as specified?) rather than processes (did you write the failing test before the implementation?). Review would focus on "does this solve the problem?" before "was the process followed?"

## Evidence

### Assumptions Explained
- **tdd-is-universal-methodology**: The theory explains why TDD is treated as universal rather than situational — in a process-correct framework, the methodology is the quality guarantee, so it must be applied uniformly regardless of whether a particular task would benefit from it.
- **user-provides-what-not-how**: The theory explains this separation — the user defines the goal (outcome), but the framework controls the process (how). This prevents the user from compromising process quality by specifying shortcuts.
- **premature-success-claims**: The theory explains why this is treated as a critical threat — in a process-correct framework, claiming success without completing the process is the cardinal sin, because the process IS the quality guarantee.

### Patterns Explained
- **test-first-iron-law**: The single most direct expression of the theory. The "iron law" framing elevates a process practice to an inviolable rule, reflecting the belief that process fidelity is non-negotiable regardless of context or outcome.
- **two-stage-review**: The mandated ordering (spec compliance THEN code quality) is a process-correct design — it checks whether the process was followed (spec compliance) before checking the outcome (code quality). In an outcome-correct framework, the ordering would be reversed or simultaneous.
- **verify-before-claim**: Process-correct verification — the agent must demonstrate it performed the verification process, not merely assert a correct outcome.
- **read-before-write**: A process discipline — always read existing code before modifying it, regardless of whether you "already know" what is there. The process step is mandatory even when the agent believes the outcome would be identical.
- **pipeline-with-hard-gates**: The rigid pipeline enforces process ordering — you cannot skip to implementation even if you are confident the outcome would be correct. Each gate verifies process completion, not outcome progress.
- **delete-and-restart**: The most extreme process-correct pattern — if process was violated, the output is considered tainted regardless of its quality, and must be deleted and recreated through correct process.

### Interceptions Explained
- **tdd-rationalization-table**: Intercepts attempts to skip a process step (TDD). The rebuttals do not argue "your code will be wrong without tests" (outcome argument) — they argue "you must write the test first" (process argument). This is a purely process-correct interception.
- **one-percent-skill-threshold**: A process gate — if there is even a 1% chance a skill applies, the agent must load and follow it. This errs heavily toward process inclusion rather than outcome-based judgment about whether the skill is actually needed.
- **process-violation-nuclear-enforcement**: The theory explains why process violations are treated as unrecoverable — in a process-correct framework, the process IS the quality, so violating it means quality cannot be recovered without starting over.

## Explanatory Power

### What This Theory Predicts
1. **No outcome-based success metrics**: The framework should lack functional acceptance criteria, user-defined success measures, or goal-backward verification.
2. **Process violations treated more severely than outcome failures**: Skipping a step should be punished more harshly than producing incorrect output through correct process.
3. **Review should be process-auditing, not outcome-judging**: Reviewers should check "were the steps followed?" before "is the result good?"
4. **No exceptions to process, even for trivial tasks**: Since process IS quality, there should be no fast-path for simple changes that clearly do not need the full pipeline.
5. **The specification for plans must describe process, not outcomes**: Plans should be step-by-step procedures, not goal-state descriptions.

### Predictions Confirmed
- Prediction 1: Confirmed — no goal-backward verification, no functional acceptance criteria, no outcome-based metrics found.
- Prediction 2: Confirmed — process-violation-nuclear-enforcement (delete and restart) is the harshest penalty in the framework, applied to process violations regardless of outcome quality.
- Prediction 3: Confirmed — two-stage review checks spec compliance (process) before code quality (outcome), and this ordering is mandated.
- Prediction 4: Confirmed — the novelty theory confirms uniform treatment; no fast-path exists.
- Prediction 5: Confirmed — plans must be clear enough for "an enthusiastic junior engineer with poor taste, no judgment, no project context, and an aversion to testing" — i.e., the plan must encode the process explicitly enough that it succeeds even without outcome judgment.

### Predictions Not Yet Tested
- **Process-correct frameworks will produce more consistent but less creative output**: If process is mandated uniformly, output variance should be lower (both fewer failures and fewer exceptional successes). Testing requires comparing output distributions across frameworks.
- **Users of process-correct frameworks will report frustration with overhead on simple tasks**: The lack of fast-path should create user friction on trivial tasks. Testing requires user surveys or framework issue trackers.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly process-correct | TDD Iron Law, two-stage review with mandated ordering, process-violation-nuclear-enforcement, no outcome metrics |
| GSD | outcome-correct | Goal-backward verification, 4-level artifact depth, functional acceptance criteria, process flexibility |

## Interactions With Other Theories

The quality theory is tightly coupled to the **error theory** — because the agent rationalizes (error theory), you cannot trust its outcome judgments, so you must verify process instead (quality theory). It reinforces the **compliance theory** — process-correctness requires the agent to follow steps even when it believes they are unnecessary, which requires strong persuasion engineering to maintain compliance. It constrains the **autonomy theory** — process-correctness demands oversight at each process gate, mandating constant oversight. It shapes the **specification theory** — plans must encode process explicitly because the "junior engineer" standard means outcome-judgment cannot be assumed. It eliminates flexibility in the **novelty theory** — if process IS quality and quality is non-negotiable, then the process cannot be adapted for different task types.
