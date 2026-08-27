# Theory: Context Rot as Primary Threat

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: error-theory
- **Spectrum Position**: strongly architectural
- **Date Extracted**: 2026-03-31

## The Theory

GSD holds that agent failure is primarily an architectural phenomenon, not a psychological one. The central threat is context rot: as the context window fills, LLM output quality degrades along a predictable curve (PEAK at 0-30%, GOOD at 30-50%, DEGRADING at 50-70%, POOR at 70%+). This degradation is treated as a physical law of current LLMs -- it cannot be argued away, coached away, or persuaded away. The only remedy is fresh context. Secondary threats (stub production, summary unreliability) are downstream consequences of the same architectural constraint: when context budget runs low, the model takes shortcuts. GSD's entire multi-agent architecture -- fresh 200K context per agent, 2-3 tasks per plan, wave-based parallel execution -- exists to keep every agent operating in the PEAK-to-GOOD range. The framework does not model agents as adversaries who rationalize; it models them as workers who fatigue.

## Spectrum Positioning

### The Spectrum
Theories of agent failure range from psychological to architectural:
- `psychological` <-------------> `architectural`

### This Framework's Position
GSD sits at the strongly architectural end. Its error model treats quality degradation as a function of context utilization percentage, not of agent motivation or reasoning quality. Evidence:
- The quality degradation curve is quantified with specific percentage breakpoints, framed as an engineering constraint rather than a behavioral tendency.
- The primary defense (fresh context per agent) is a structural reset, not a behavioral instruction.
- Context monitoring is automated through hooks (gsd-context-monitor.js), not through self-monitoring instructions.
- Stub production is treated as a predictable output failure mode with 35+ grep-detectable patterns, not as a sign of agent laziness or rationalization.
- Summaries are architecturally distrusted ("Do NOT trust SUMMARY.md claims") rather than psychologically coached toward honesty.

### What the Opposite Would Look Like
A framework at the psychological end would model agents as skilled rationalizers whose primary failure mode is motivated reasoning. It would invest heavily in thought-level interceptions: rationalization detection tables, sycophancy countermeasures, commitment and consistency principles to lock agents into stated intentions. It would frame rules as social contracts ("you committed to X, so you must do X") rather than engineering constraints ("context above 50% produces degraded output"). The Superpowers framework exemplifies this opposite position.

## Evidence

### Assumptions Explained
- **context-rot-degrades-output** (`assumptions/get-shit-done--llm-behavior--context-rot-degrades-output.md`): The foundational assumption of the theory. Quality degradation is an architectural property of LLMs, not a behavioral choice.
- **fresh-context-per-agent** (`assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md`): The primary countermeasure. If context rot is the threat, fresh context is the cure. Each agent gets 200K tokens of pristine workspace.
- **summaries-cannot-be-trusted** (`assumptions/get-shit-done--llm-behavior--summaries-cannot-be-trusted.md`): Downstream consequence of context rot. Summaries are produced late in the context window when quality has degraded, making them inherently unreliable.
- **agents-produce-stubs** (`assumptions/get-shit-done--llm-behavior--agents-produce-stubs.md`): Another downstream consequence. Stub production is the specific failure mode of context-fatigued agents -- they produce the shape of code without the substance.
- **file-based-state-suffices** (`assumptions/get-shit-done--agent-capability--file-based-state-suffices.md`): If each agent starts with fresh context, state must be externalized to files. The externalization architecture is a direct consequence of the context rot model.

### Patterns Explained
- **quality-degradation-awareness** (`patterns/get-shit-done--cognitive--quality-degradation-awareness.md`): The agent is told to be aware of its own degradation curve -- the only self-monitoring instruction in an otherwise structural defense, functioning as a secondary warning system.
- **context-budget-estimation** (`patterns/get-shit-done--cognitive--context-budget-estimation.md`): Plans are sized to keep agents in the PEAK-to-GOOD range (~50% target). The budget is a direct operationalization of the degradation curve.
- **two-step-context-assembly** (`patterns/get-shit-done--cognitive--two-step-context-assembly.md`): Context is assembled in two steps (digest first, then selective deep read) to minimize unnecessary context consumption. Every token counts because context rot is the enemy.
- **wave-based-parallel-execution** (`patterns/get-shit-done--organizational--wave-based-parallel-execution.md`): Multiple agents in parallel, each with fresh context, is more context-efficient than one agent doing everything serially and accumulating rot.
- **thin-orchestrator-delegation** (`patterns/get-shit-done--organizational--thin-orchestrator-delegation.md`): The orchestrator stays thin (minimal context consumption) and delegates real work to fresh-context agents. A fat orchestrator would itself suffer context rot.

### Interceptions Explained
- **stub-detection-patterns** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): 35+ grep patterns detect the output artifacts of context rot -- stubs, placeholders, TODOs. These are architectural detection mechanisms, not psychological redirections.
- **four-level-anti-stub-defense** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): The 4-level verification depth (exists -> substantive -> wired -> data-flows) is an architectural quality ladder designed to catch progressively subtler forms of incomplete output.
- **context-consumption-awareness** (`interceptions/get-shit-done--attention-director--context-depletion-warning.md`): Context monitoring hooks inject warnings at 35% remaining and critical alerts at 25% remaining. These are automated architectural signals, not persuasion.
- **checkpoint-gate-system** (`interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md`): Gates between phases ensure each agent's output is verified before the next agent consumes it, preventing context-rot-degraded output from propagating.

## Explanatory Power

### What This Theory Predicts
1. **No persuasion psychology**: If errors are architectural, persuasion is irrelevant. We should find no Cialdini principles, no commitment-consistency techniques, no social proof appeals. *Confirmed.*
2. **Quantified thresholds**: If degradation is modeled as an engineering constraint, the framework should specify numeric thresholds. *Confirmed* (50% target, 70% warning, 80% blocker).
3. **Agent count over agent duration**: The framework should prefer spawning many short-lived agents over fewer long-lived ones, even at higher total token cost. *Confirmed* (wave-based parallel execution, 2-3 tasks per plan).
4. **Automated detection over self-correction**: The framework should invest in automated pattern detection (grep, hooks) rather than agent self-monitoring. *Confirmed* (35+ stub patterns, context monitor hook).
5. **Structural distrust of late-context output**: Anything produced late in a context window (summaries, final reports) should be architecturally distrusted. *Confirmed* (summaries-cannot-be-trusted assumption, separate verifier agent).

### Predictions Confirmed
- No persuasion psychology found anywhere in GSD framework (prediction 1).
- Specific numeric thresholds at 50%/70%/80% context utilization (prediction 2).
- Wave-based parallel execution spawns many fresh agents rather than running one long agent (prediction 3).
- 35+ grep patterns for stub detection, context monitor hooks for automated warnings (prediction 4).
- SUMMARY.md explicitly distrusted; separate verifier agent with fresh context re-checks all claims (prediction 5).

### Predictions Not Yet Tested
- **Model-specific degradation curves**: If context rot is truly architectural, different model sizes should have different curves. GSD uses the same thresholds for Opus/Sonnet/Haiku -- does degradation actually vary by model?
- **Context quality vs. context quantity**: GSD models rot as a function of utilization percentage. An alternative hypothesis is that rot depends on context quality (relevant vs. irrelevant content). A framework testing this hypothesis would invest in context pruning rather than fresh context.
- **Degradation cliff vs. gradual decline**: GSD models a gradual 4-stage curve. If degradation is actually a sudden cliff (fine until 80%, then catastrophic), the defensive strategy would shift from early budgeting to cliff detection.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly architectural | Context rot curve, fresh context per agent, automated stub detection, no persuasion psychology |
| Superpowers | Strongly psychological | Rationalization as primary threat, Cialdini/Meincke persuasion principles, thought-level interceptions, commitment-consistency enforcement |

## Interactions With Other Theories

- **Compliance theory**: The architectural error model directly predicts the structural compliance theory. If errors come from architecture, compliance must be engineered through architecture -- not persuaded through psychology.
- **Quality theory**: Context rot explains why GSD defines quality as outcome-correctness rather than process-compliance. A process-compliant agent in a rotted context will follow all the steps but produce garbage. Only outcome verification (goal-backward) catches this.
- **Externalization theory**: If fresh context per agent is the defense against context rot, then all state must be externalized to files. The prosthetic cognition theory is a direct architectural consequence of the error theory.
- **Autonomy theory**: The graduated autonomy model (4 deviation rules) is calibrated to what agents can safely do within a fresh, unrotted context. Agents are trusted more because they operate in known-good conditions.
- **Specification theory**: Dream-to-spec collaborative discovery front-loads human intent into artifacts that persist across fresh-context boundaries. The intent cannot live in context (it would rot); it must live in files.
- **Novelty theory**: Adaptive treatment (discovery levels) is partly about context budget management. Novel tasks consume more context for research, so they need deeper investigation budgets to stay in the PEAK-to-GOOD range.
