# Pattern: Model Tiering — Haiku for Exploration

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-explore.md
- **Lines**: frontmatter (agentMetadata)
- **Quote**:
> agentMetadata:
>   agentType: 'Explore'
>   model: 'haiku'
>   whenToUseDynamic: true

### Additional Occurrences

**Plan agent inherits parent model** (system-prompts/agent-prompt-plan-mode-enhanced.md, frontmatter):
> agentMetadata:
>   agentType: 'Plan'
>   model: 'inherit'

**Explore agent usage trigger** (agent-prompt-explore.md, whenToUse):
> Fast agent specialized for exploring codebases. Use this when you need to quickly find files by patterns (eg. "src/components/**/*.tsx"), search code for keywords (eg. "API endpoints"), or answer questions about the codebase (eg. "how do API endpoints work?"). When calling this agent, specify the desired thoroughness level: "quick" for basic searches, "medium" for moderate exploration, or "very thorough" for comprehensive analysis across multiple locations and naming conventions.

**Explore as parallel fan-out in plan mode** (system-reminder-plan-mode-is-active-5-phase.md, framework report):
> In 5-phase plan mode, the main agent spawns parallel Explore agents (up to a configurable maximum) for codebase exploration, then parallel Plan agents for design from different perspectives.

## Pattern Description

Claude Code assigns the cheapest available model (Haiku) specifically to the Explore sub-agent, which handles all read-only codebase search tasks: finding files by glob pattern, searching by regex, answering questions about the codebase. The Plan sub-agent — which performs architectural reasoning — inherits the parent model. Execution agents (General Purpose, Worker Fork, Verification Specialist) use the full-capability model.

This produces a three-tier model assignment:
1. **Explore (Haiku)**: read-only search, parallelized fan-out, no synthesis required
2. **Plan (inherit)**: architectural reasoning, tradeoff analysis, structured output — full parent model
3. **Execute (full)**: code editing, verification, orchestration — full parent model

The Explore agent is also marked `whenToUseDynamic: true`, meaning the framework dynamically evaluates when to invoke it rather than prescribing fixed trigger conditions. This reflects the implicit claim that exploration is the highest-frequency, most parallelizable, and least reasoning-intensive phase of the agent loop — and therefore the ideal candidate for a cheaper model.

Notably, the Explore agent's `whenToUse` exposes a thoroughness parameter ("quick" / "medium" / "very thorough") — the caller can tune the effort level of the cheap-model agent without upgrading to an expensive one.

## Underlying Theory

The framework's implicit claim: **task complexity is hierarchical, and model strength should match the reasoning demand of the task, not the importance of the task's output**.

Exploration outputs (file paths, code excerpts) are high-volume, low-ambiguity, and externally verifiable — either the file exists at that path or it doesn't. There is no synthesis judgment required. A cheaper model that runs faster and can be parallelized more aggressively produces better net outcomes than a powerful model that runs serially.

Contrast with planning: the Plan agent must weigh architectural tradeoffs, consider multiple approaches, and produce a structured recommendation. Wrong synthesis here has high downstream cost. Model inheritance (full capability) is the correct assignment.

This model of "match model to reasoning demand, not task importance" is structurally different from "use cheap models for unimportant tasks." Exploration is critically important — it gates everything downstream — but its reasoning demand is low.

## Mechanism

### Structure
1. Coordinator assesses task: does it require reading/finding vs. reasoning/planning vs. acting?
2. If read-only search → spawn Explore with Haiku; parallelization encouraged ("wherever possible try to spawn multiple parallel tool calls")
3. If architectural reasoning → spawn Plan with inherited (full) model
4. If execution → use main context with full model
5. Throughput compound: multiple Haiku Explore agents run in parallel for the cost of one full-model sequential search

### Enforcement
- `model: 'haiku'` is hardcoded in agentMetadata frontmatter — not a default, not a suggestion
- Explore's `disallowedTools` (Agent, ExitPlanMode, Edit, Write, NotebookEdit) enforces that it cannot escalate into execution
- Plan's `model: 'inherit'` prevents downgrade from a cheaper orchestrator model
- Explore's read-only prohibition enforces that it cannot accidentally generate output requiring expensive reasoning

### Variations
- **Thoroughness levels**: Within Haiku, the caller can request "quick" / "medium" / "very thorough" to adjust effort without model upgrade
- **Plan mode fan-out**: Plan mode spawns multiple parallel Explore agents then multiple parallel Plan agents — Haiku parallelization amplifies the cost advantage
- **Fork vs. fresh agent**: A fork (omitting subagent_type) inherits the parent model and cache; Explore (fresh agent with subagent_type) uses Haiku. The choice between forking and launching an Explore agent is thus also a model-tier choice

## Cross-References

### Relies On Assumptions
- File search is lower reasoning-demand than architectural planning
- Haiku is adequate for glob/regex/read tasks without quality loss
- Parallelizing cheap agents is more efficient than serializing expensive ones
- The exploration-to-plan-to-execute pipeline reliably separates phases with different reasoning demands

### Protected By Interceptions
- Explore's disallowedTools list prevents it from executing writes — enforces that it stays in the cheap-model domain
- Plan's model: inherit prevents the orchestrator from downgrading planning to Haiku
- Explore's read-only prohibition prevents scope escalation into reasoning-intensive territory

### Composes With Patterns
- Parallelization investment (fan-out of multiple Haiku agents amplifies cost savings)
- Plan mode 5-phase structure (phase 2 Explore fan-out is the primary consumer of this pattern)
- /batch parallelization (batch research phase also benefits from cheap-model parallel exploration)

### Instances Across Frameworks
- **BMAD**: Party mode has per-round dynamic model selection ("faster/cheaper models for brief takes, the default for substantive analysis") — similar principle but applied per-interaction rather than per-agent-type
- Claude Code is distinctive in encoding model tier as a static property of the agent type definition, not a dynamic choice at call time

## Economic Attributes
- **Cost Tier**: low (Haiku is the cheapest available Claude model; fan-out of parallel Haiku agents still cheaper than single full-model call for equivalent coverage)
- **When to Skip**: Never skippable — model: 'haiku' is hardcoded in the Explore agent definition. The only bypass is to use a fork (inherits parent model) instead of an Explore agent, which is appropriate when the research task requires synthesis beyond search.
- **Tradeoff**: Gained: dramatically lower per-query cost, lower latency per agent, aggressive parallelization of exploration. Sacrificed: Haiku's shallower reasoning may miss non-obvious patterns that require synthesis (e.g., "what is the implicit contract between module A and module B?"). The framework implicitly accepts this limitation by separating the synthesis step into the Plan agent.
