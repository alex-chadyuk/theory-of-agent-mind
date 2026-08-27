# Theory: Adaptive Treatment by Discovery Level

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: novelty-theory
- **Spectrum Position**: strongly adaptive-treatment
- **Date Extracted**: 2026-03-31

## The Theory

GSD holds that different tasks deserve fundamentally different treatment based on their novelty. Instead of forcing all work through a single rigid pipeline, the framework dynamically scales its process intensity based on task novelty indicators. The 4 discovery levels (Skip/Quick/Standard/Deep) determine how much research, specification, and verification investment a task receives. This is complemented by multiple execution modes (quick, fast, autonomous) that trade thoroughness for speed. The implicit theory is that uniform treatment is wasteful: applying Deep discovery to a one-line config change wastes context and time, while applying Skip discovery to a novel architectural decision produces shallow, brittle plans. The framework's investment in novelty classification reflects a belief that the optimal process is a function of the problem, not a constant.

## Spectrum Positioning

### The Spectrum
Novelty theories range from uniform treatment to adaptive treatment:
- `uniform-treatment` <-------------> `adaptive-treatment`

### This Framework's Position
GSD sits at the strongly adaptive-treatment end:
- **4 discovery levels**: Skip (known solution, no research needed), Quick (mostly known, light validation), Standard (partially novel, moderate research), Deep (genuinely novel, extensive research with fan-out). Each level prescribes a different research depth, planning detail, and verification investment.
- **Multiple execution modes**: Quick mode (minimal planning, fast execution), fast mode (reduced verification), autonomous mode (minimal human checkpoints). These modes are selected based on task characteristics, not applied uniformly.
- **Research depth scaling**: Novel tasks trigger fan-out-fan-in research (multiple subagents exploring different aspects), while routine tasks may skip research entirely. The research investment is proportional to uncertainty.
- **TDD detection heuristic**: TDD is applied selectively based on task type ("Can you write expect(fn(input)).toBe(output)?"). This is adaptive treatment of testing, not a uniform mandate.
- **Model tier matching**: Different model tiers (Haiku/Sonnet/Opus) are assigned to different task types. Opus handles planning (novel), Sonnet handles execution (routine), Haiku handles simple tasks. The model investment scales with task complexity.
- **Context budget scaling**: Novel tasks receive larger context budgets for research; routine tasks are kept lean. The context investment is proportional to the information needed.

### What the Opposite Would Look Like
A uniform-treatment framework would apply the same pipeline to every task regardless of novelty. Every task would go through the same research phase, the same specification phase, the same implementation phase, and the same verification phase. There would be no quick mode, no discovery levels, and no selective TDD. Every task would use the same model tier. The pipeline would be optimized for the median task, which means it would be too heavy for simple tasks and too light for complex ones. The Superpowers framework exemplifies this with its single rigid pipeline applied uniformly to all tasks, the same TDD mandate for everything, and no mechanism for scaling process intensity by novelty.

## Evidence

### Assumptions Explained
- **model-tiers-match-task-complexity** (`assumptions/get-shit-done--llm-behavior--model-tiers-match-task-complexity.md`): The adaptive treatment extends to model selection. Novel/complex tasks get Opus; routine execution gets Sonnet; simple tasks get Haiku. This is resource allocation by novelty.
- **context-rot-degrades-output** (`assumptions/get-shit-done--llm-behavior--context-rot-degrades-output.md`): Context rot is more dangerous for novel tasks (which need more context for research) than for routine tasks (which need minimal context). Adaptive treatment accounts for this by budgeting more context for novel tasks while keeping routine tasks lean.
- **plans-are-sufficient-prompts** (`assumptions/get-shit-done--agent-capability--plans-are-sufficient-prompts.md`): Plan detail scales with task novelty. Deep-discovery tasks produce detailed plans with extensive must-haves; Skip-level tasks may produce minimal plans or bypass planning entirely. The "sufficient prompt" threshold varies by novelty level.
- **fresh-context-per-agent** (`assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md`): Fresh context per agent enables adaptive treatment because each agent can be configured for the appropriate research depth without carrying baggage from previous tasks. A Skip-level agent starts lean; a Deep-level agent starts with rich research context.
- **spec-driven-over-ad-hoc** (`assumptions/get-shit-done--development-workflow--spec-driven-over-ad-hoc.md`): Even the adaptive treatment is spec-driven -- it is the specification depth that varies by novelty, not the commitment to having a specification. Skip-level tasks still have specifications; they are just lighter.

### Patterns Explained
- **discovery-level-protocol** (`patterns/get-shit-done--behavioral--discovery-level-protocol.md`): The core adaptive mechanism. 4 levels (Skip/Quick/Standard/Deep) classify tasks by novelty and prescribe proportional process investment. This is the operational definition of adaptive treatment.
- **fan-out-fan-in-research** (`patterns/get-shit-done--organizational--fan-out-fan-in-research.md`): Used for Deep discovery tasks. Multiple subagents explore different aspects of a novel problem in parallel, then their findings are synthesized. This pattern is never invoked for Skip or Quick tasks -- it exists specifically for high-novelty work.
- **context-budget-estimation** (`patterns/get-shit-done--cognitive--context-budget-estimation.md`): Context budgets are estimated based on task characteristics, including novelty. Novel tasks receive larger research budgets; routine tasks are budgeted tightly. This is adaptive resource allocation at the context level.
- **tdd-detection-heuristic** (`patterns/get-shit-done--cognitive--tdd-detection-heuristic.md`): TDD is applied selectively based on whether the task's output is testable with input/output assertions. This is adaptive treatment of the testing methodology -- applied where it adds value, skipped where it does not.
- **two-step-context-assembly** (`patterns/get-shit-done--cognitive--two-step-context-assembly.md`): Context assembly depth varies by discovery level. Deep tasks do extensive digest-then-read; Quick tasks do minimal reads. The two-step pattern is the mechanism; the discovery level determines its intensity.
- **mandatory-initial-read** (`patterns/get-shit-done--behavioral--mandatory-initial-read.md`): Even Skip-level tasks require reading the mandatory files (STATE.md, REQUIREMENTS.md, etc.). This is the minimum treatment floor -- adaptive treatment has a lower bound.
- **wave-based-parallel-execution** (`patterns/get-shit-done--organizational--wave-based-parallel-execution.md`): Waves can contain a mix of task novelty levels. Quick tasks complete fast; Deep tasks take longer. The wave architecture handles heterogeneous task durations naturally.

### Interceptions Explained
- **analysis-paralysis-guard** (`interceptions/get-shit-done--thought--analysis-paralysis-guard.md`): Prevents over-research on tasks that do not warrant it. If the agent is researching too deeply for the task's discovery level, the guard fires. This enforces the upper bound of adaptive treatment -- do not treat a Quick task like a Deep task.
- **anti-enterprise-pattern-detection** (`interceptions/get-shit-done--thought--anti-enterprise-pattern-detection.md`): Prevents over-engineering on simple tasks. If the agent produces enterprise-grade architecture for a straightforward feature, the detector catches it. This is adaptive treatment enforcement at the output level -- the complexity of the output should match the novelty of the task.
- **context-consumption-awareness** (`interceptions/get-shit-done--attention-director--context-depletion-warning.md`): Context monitoring is especially critical for Deep discovery tasks, which consume more context during research. The warnings help agents stay within their discovery level's context budget.
- **plan-quality-dimensions** (`interceptions/get-shit-done--attention-director--must-haves-forced-derivation.md`): Plan quality evaluation scales with the expected plan depth. Plans for Deep tasks should have comprehensive must-haves; plans for Quick tasks should have focused, minimal must-haves.

## Explanatory Power

### What This Theory Predicts
1. **Multiple execution modes**: If treatment is adaptive, the framework should offer multiple modes for different situations (quick, fast, autonomous, standard). *Confirmed.*
2. **Research investment scaling**: Novel tasks should get more research investment than routine tasks. *Confirmed* (fan-out-fan-in research for Deep; no research for Skip).
3. **Model tier matching**: Different model tiers should be assigned based on task complexity/novelty. *Confirmed* (Opus for planning, Sonnet for execution, Haiku for simple tasks).
4. **Selective methodology**: Methodologies like TDD should be applied selectively rather than universally. *Confirmed* (TDD detection heuristic).
5. **Process minimum floor**: Even the lightest adaptive treatment should include some minimum standard (mandatory reads, basic verification). *Confirmed* (mandatory-initial-read applies even to Skip-level tasks).
6. **Novelty classification mechanism**: The framework should have an explicit mechanism for determining task novelty. *Confirmed* (discovery level protocol with indicators for each level).

### Predictions Confirmed
- Multiple execution modes exist (quick, fast, autonomous) with different process intensities (prediction 1).
- Fan-out-fan-in research used for Deep tasks; Skip tasks bypass research entirely (prediction 2).
- Model tiers are assigned by task type: Opus for planning, Sonnet for execution (prediction 3).
- TDD detection heuristic applies TDD selectively (prediction 4).
- Mandatory-initial-read provides a minimum floor even for Skip tasks (prediction 5).
- Discovery level protocol explicitly classifies tasks into 4 novelty levels with indicators (prediction 6).

### Predictions Not Yet Tested
- **Novelty classification accuracy**: The discovery level protocol relies on indicators to classify tasks. If the indicators misclassify (treating a genuinely novel task as Quick, or a routine task as Deep), the adaptive treatment produces suboptimal results. Measuring classification accuracy against actual task difficulty would test this.
- **Mode switching cost**: Switching between modes (quick, fast, autonomous, standard) may introduce overhead as the framework reconfigures. If mode switching is expensive, the adaptive treatment may be net-negative for mixed-novelty workloads.
- **Diminishing returns on research depth**: Does Deep discovery actually produce better outcomes than Standard for genuinely novel tasks? Comparing plan quality and execution success rates across discovery levels would test whether the additional research investment pays off.
- **Developer intervention patterns**: If the framework correctly matches process intensity to novelty, human interventions (checkpoint decisions, deviation escalations) should cluster around novelty misclassification cases. Tracking intervention patterns would reveal classification accuracy.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly adaptive-treatment | 4 discovery levels, multiple execution modes, selective TDD, model tier matching, research depth scaling |
| Superpowers | Uniform-treatment | Same rigid pipeline for all tasks, universal TDD mandate, no discovery levels, no quick mode, no model-based process scaling |

## Interactions With Other Theories

- **Error theory**: Novel tasks consume more context for research, making them more vulnerable to context rot. The adaptive treatment theory responds to this by budgeting fresh-context agents proportionally -- Deep tasks may spawn more research agents to keep each one in the PEAK range.
- **Compliance theory**: Adaptive treatment uses the same structural compliance mechanisms (deviation rules, checkpoints) regardless of discovery level, but the density of these mechanisms scales. Deep tasks may have more verification checkpoints than Quick tasks.
- **Quality theory**: Outcome verification depth scales with novelty. Deep tasks produce more comprehensive must-haves (more truths, more artifacts, more key links) than Quick tasks. The quality ladder is applied with appropriate thoroughness for each novelty level.
- **Specification theory**: Discovery levels directly determine specification depth. Deep discovery feeds into detailed dream-to-spec translation with extensive research; Skip discovery produces minimal specifications for well-understood tasks.
- **Autonomy theory**: Task novelty modulates the autonomy gradient. Routine tasks (Skip/Quick) can be executed with maximum autonomy because the deviation risk is low. Novel tasks (Standard/Deep) may require more human checkpoints because the probability of consequential deviations is higher.
- **Externalization theory**: The discovery level itself is externalized (recorded in planning artifacts) so that downstream agents know how thoroughly the task was researched and how detailed the specification should be. This metadata travels through the prosthetic cognitive system.
