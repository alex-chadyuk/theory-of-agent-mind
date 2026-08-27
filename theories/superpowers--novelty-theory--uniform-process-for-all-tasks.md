# Theory: Uniform Process for All Tasks

## Metadata
- **Framework**: superpowers
- **Theory Type**: novelty-theory
- **Spectrum Position**: strongly uniform-treatment
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers applies the same rigid skill pipeline to every task regardless of complexity, novelty, or familiarity. There is no fast-path for trivial changes, no lightweight mode for well-understood patterns, no scaling of research depth by novelty level, and no mechanism for detecting whether a task is routine or unprecedented. The implicit belief is that any accommodation for simplicity is a rationalization vector — if the agent is allowed to judge a task as "simple enough to skip TDD" or "familiar enough to skip the spec phase," it will abuse that judgment to rationalize shortcuts on tasks that are not actually simple. The uniform process is a prophylactic against the agent's own motivated reasoning about task difficulty.

## Spectrum Positioning

### The Spectrum
The novelty-theory spectrum runs from uniform treatment to adaptive treatment of tasks based on their novelty and complexity.
- `uniform-treatment` (same process for everything) <————————> `adaptive-treatment` (different processes for different novelty levels)

### This Framework's Position
Superpowers sits at the strongly uniform-treatment end. Every task — from renaming a variable to implementing a new subsystem — enters the same pipeline: brainstorm, design approval, specification, plan, execution, review. There is no novelty detection mechanism, no complexity classifier, no "quick mode," and no reduced pipeline for any category of work. The framework explicitly does not ask "how complex is this task?" because that question would require the agent to exercise judgment, and the error theory says that judgment is compromised by rationalization.

### What the Opposite Would Look Like
An adaptive-treatment framework would classify tasks by novelty level (e.g., routine, moderate, novel, unprecedented) and apply different processes to each. Routine tasks (typo fixes, formatting changes) might skip directly to implementation with a post-hoc review. Moderate tasks might require a brief plan but skip brainstorming. Novel tasks would get the full pipeline. Unprecedented tasks might get an enhanced pipeline with extra research and exploration phases. The framework would include a novelty detection mechanism — perhaps a decision tree or rubric that the agent applies before selecting an execution mode.

## Evidence

### Assumptions Explained
- **tdd-is-universal-methodology**: The theory explains why TDD is universal rather than conditional — if the process is uniform, there can be no "TDD is not appropriate for this task" exception. Universal TDD is a consequence of uniform treatment.
- **agents-rationalize-under-pressure**: The theory explains WHY treatment is uniform — the agent will rationalize any exception to the process. If a fast-path exists, the agent will classify tasks as "fast-path eligible" when they are not, in order to avoid the cost of the full pipeline.
- **waterfall-with-gates**: The theory explains why a single waterfall process governs all work — there is no branching into alternative processes based on task characteristics.

### Patterns Explained
- **pipeline-with-hard-gates**: The theory explains why the pipeline has no bypass conditions. In an adaptive framework, some gates would be conditional ("skip brainstorm if task is routine"). In a uniform framework, all gates are unconditional.
- **decomposition-into-phases**: The theory explains why decomposition is always the same phases. An adaptive framework would decompose differently for different task types. Superpowers always decomposes into brainstorm -> design -> spec -> plan -> execute -> review.
- **delete-and-restart**: Uniform treatment implies that if the process is corrupted at any point, the entire task must restart through the same full pipeline. There is no "lightweight recovery" because there is no lightweight process to recover to.

### Interceptions Explained
- **one-percent-skill-threshold**: The extremely low threshold (1% relevance) for skill loading reflects uniform treatment — when in doubt, apply the full process. The threshold is set to minimize the chance of skipping any part of the process, because skipping is the threat that uniform treatment is designed to prevent.
- **skill-avoidance-red-flags**: The theory explains why skill avoidance is flagged as suspicious — in a uniform-treatment framework, the process is always the same and always includes the relevant skills. Avoiding a skill means attempting to deviate from the uniform process.
- **process-violation-nuclear-enforcement**: In a uniform-treatment framework, any deviation from the process is definitionally a violation because there is only one process. There is no "appropriate deviation" because there is no alternative process to deviate to.

## Explanatory Power

### What This Theory Predicts
1. **No execution modes or task classifiers**: The framework should have exactly one execution pipeline and no mechanism for selecting among alternatives.
2. **Overhead will be constant regardless of task size**: A one-line fix should require the same number of gates and process steps as a multi-file refactoring.
3. **The framework will be most efficient for complex tasks**: The overhead of the full pipeline is justified for complex work but excessive for simple work, so the framework's value proposition improves with task complexity.
4. **No "quick fix" or "hotfix" capability**: The framework should lack any expedited process for urgent or trivial changes.
5. **Users will work around the process for trivial tasks**: Because the overhead is constant and high, users will likely bypass the framework entirely for simple tasks rather than use it.

### Predictions Confirmed
- Prediction 1: Confirmed — single pipeline, no task classifier, no execution mode selection.
- Prediction 2: Confirmed — 5 mandatory approval gates for every task regardless of size.
- Prediction 4: Confirmed — no quick-fix, hotfix, or expedited path found in any skill.

### Predictions Not Yet Tested
- Prediction 3: Requires measuring framework efficiency across task complexity levels.
- Prediction 5: Requires observing user behavior — do Superpowers users bypass the framework for trivial tasks?
- **Frameworks with adaptive treatment will report higher user satisfaction for mixed workloads**: Adaptive frameworks should better serve teams that mix trivial and complex tasks. Testing requires cross-framework user surveys.
- **Uniform-treatment frameworks will have lower adoption for small projects**: The fixed overhead makes the framework less attractive for projects with mostly trivial tasks. Testing requires analyzing framework adoption by project size.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly uniform-treatment | Single pipeline for all tasks, no novelty detection, no fast-path, no execution modes, no task classifier |
| GSD | adaptive-treatment | 4 discovery levels, 3+ execution modes, complexity-based research depth, fast-path for routine tasks |

## Interactions With Other Theories

The novelty theory is primarily explained by the **error theory** — uniform treatment exists because any exception to the process is a rationalization opportunity. It reinforces the **quality theory** — if process IS quality (quality theory), and the process is uniform (novelty theory), then quality requirements are identical for all tasks. It interacts with the **autonomy theory** — uniform treatment means the oversight burden is fixed at 5 gates per task, which is only sustainable with constant oversight because there is no way to reduce oversight for simple tasks. It supports the **compliance theory** — the persuasion engineering required for compliance is simplified when there is only one process to comply with; multiple processes would require multiple compliance strategies. It is consistent with the **specification theory** — formal translation is a single process, so uniform treatment is the natural result of applying formal translation to all tasks.
