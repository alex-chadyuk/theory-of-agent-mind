# Pattern: Model Tiering in Party Mode

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 17-19
- **Quote**:
> `--model <model>` — Force all subagents to use a specific model (e.g. `--model haiku`, `--model opus`). When omitted, choose the model that fits the round: use a faster model (like `haiku`) for brief or reactive responses, and the default model for deep or complex topics. Match model weight to the depth of thinking the round requires.

### Additional Occurrences
- src/core-skills/bmad-party-mode/SKILL.md, lines 85-86: "Otherwise, pick the model that matches the round — faster/cheaper models for brief takes, the default for substantive analysis."
- src/core-skills/bmad-party-mode/SKILL.md, lines 18-19: `--solo` mode described as useful "when subagents aren't available, when speed matters more than independence, or when the user just prefers it."
- src/core-skills/bmad-party-mode/SKILL.md, lines 39-43: Agent count scales with question complexity — "Simple question: 2 agents... Complex or cross-cutting topic: 3-4 agents from different domains."

## Pattern Description

BMAD's Party Mode implements a three-tier cost model for multi-agent discussions. The orchestrator dynamically selects the cost tier based on response depth: cheap/fast models (haiku) for brief reactive takes, default models for substantive analysis, and a forced model override when the user wants explicit control. Additionally, Solo mode collapses the entire multi-agent architecture into a single LLM roleplaying all agents, trading genuine independence of thought for speed and lower cost. The number of agents spawned also scales with complexity (2 for simple, 3-4 for complex), creating a combinatorial cost gradient.

## Underlying Theory

Different cognitive tasks have different computational requirements. A brief reaction ("I agree with Sally") does not require the same reasoning depth as a detailed architectural analysis. By matching model capability to task depth, the framework avoids overspending on low-value outputs. The theory also holds that genuine multi-agent independence (via separate subagent processes) produces better diversity of thought than single-LLM roleplay, but that this diversity has a cost — and sometimes speed or availability constraints justify sacrificing it.

## Mechanism

### Structure
Three cost levers operate simultaneously:
1. **Model tier**: haiku (cheap/fast) vs default (capable) vs opus (premium), selected per round
2. **Agent count**: 2-4 agents per round, scaled to question complexity
3. **Execution mode**: subagent spawning (expensive, independent) vs solo roleplay (cheap, correlated)

Total cost per round = (model cost) x (agent count) x (execution mode multiplier)

### Enforcement
The orchestrator is instructed to "choose the model that fits the round" — this is guidance, not a hard gate. The `--model` flag provides user override. The `--solo` flag provides a mode-level override. Neither triggers validation or measurement; the orchestrator uses judgment.

### Variations
- **Forced model**: `--model opus` overrides dynamic selection, fixing cost at a constant tier
- **Solo mode**: Eliminates subagent cost entirely, but the framework explicitly warns that opinions "tend to converge and feel performative"
- **Agent rotation**: "Rotate over time — avoid the same 2 agents dominating every round" adds diversity without increasing per-round cost

## Cross-References

### Relies On Assumptions
- LLMs produce lower-quality output for complex tasks when using smaller models (capability stratification)
- Single-LLM roleplay produces correlated "opinions" that lack genuine independence
- Subagent spawning is materially more expensive than single-session generation

### Protected By Interceptions
- None explicitly. The orchestrator uses judgment without validation gates.

### Composes With Patterns
- Step-file micro-architecture (JIT loading reduces base context cost per agent)
- Persona-based role specialization (each agent has defined expertise, enabling targeted spawning)

### Instances Across Frameworks
- **Superpowers**: No model tiering. Superpowers uses uniform rigor — every task gets the same model and the same depth of analysis. There is no concept of "this task deserves less reasoning."
- **Get-Shit-Done**: Uses context budget estimation rather than model tiering. GSD's approach to cost management is about sizing work units to stay within context limits, not about selecting cheaper models for lighter tasks. The discovery-level protocol (4 levels) is analogous in spirit — calibrating research investment to need — but operates at the task level, not the model level.

### Theory Linkage
BMAD's model tiering reflects a belief that LLM cost optimization is a legitimate design concern for agentic systems, not just an infrastructure detail. This contrasts with frameworks that treat model selection as an environment variable rather than a first-class architectural decision.

## Economic Attributes
- **Cost Tier**: low (solo/haiku) to high (opus/4-agent subagent), dynamically selected
- **When to Skip**: When all discussions require deep analysis (force default model), or when cost is irrelevant (force opus)
- **Tradeoff**: Cheaper models and solo mode sacrifice reasoning depth and independence of thought for reduced cost and latency. The framework explicitly acknowledges this: solo mode opinions "tend to converge and feel performative."
