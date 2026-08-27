# Theory: Artifact Cascade as Hybrid Cognition

## Metadata
- **Framework**: spec-kit
- **Theory Type**: externalization-theory
- **Spectrum Position**: moderate hybrid (artifact cascade as persistent external memory, templates loaded into context as procedural cognition -- neither purely in-context nor purely prosthetic)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit distributes cognition across two complementary systems: an externalized artifact cascade (constitution.md, spec.md, plan.md, research.md, data-model.md, contracts/, tasks.md) that serves as persistent project memory, and context-injected templates (spec-template.md, plan-template.md, tasks-template.md, checklist-template.md) that serve as procedural cognition within each command. The artifact cascade is genuine externalization -- it persists across sessions, constrains downstream stages, and enables cross-artifact analysis. But unlike GSD's prosthetic cognition (where files replace in-context cognition entirely and agents start with no memory), Spec Kit's artifacts are consumed within context: each command loads its upstream artifacts into the prompt and reasons about them in-context. The framework does not spawn fresh-context agents that read files as their only cognitive resource; it uses a single agent that loads artifacts into its context window as supplementary memory. This creates a hybrid model: the artifacts are external (they persist and constrain), but the cognition that processes them is internal (in-context reasoning about loaded artifacts).

## Spectrum Positioning

### The Spectrum
The externalization-theory spectrum runs from cognition-in-context to prosthetic cognition as the primary location of agent reasoning and memory.
- `cognition-in-context` (everything in the prompt, skills loaded on demand) <---------> `prosthetic-cognition` (cognition distributed across files, tools, persistent state)

### This Framework's Position
Spec Kit occupies the moderate center of the spectrum, combining elements of both endpoints:

**Externalization elements (pulling toward prosthetic cognition):**
- **Artifact cascade**: constitution.md -> spec.md -> plan.md -> tasks.md is a persistent chain of artifacts where each constrains the next. These are external cognitive artifacts that encode project decisions and survive across sessions.
- **Constitution as persistent governance**: `.specify/memory/constitution.md` is a durable project memory that constrains all features. It is created once and referenced repeatedly -- a persistent cognitive resource.
- **Research and design artifacts**: research.md, data-model.md, contracts/, quickstart.md externalize technical decisions made during the plan phase. These persist for consumption by downstream commands.
- **Cross-artifact analysis**: The analyze command builds semantic models from external artifacts and checks consistency between them. This is externalized metacognition -- the quality of the agent's external cognitive artifacts is evaluated across the artifact set.
- **Feature directory structure**: Each feature has a dedicated directory (specs/[###-feature]/) containing all its artifacts. This is spatial externalization -- the filesystem organizes cognitive products by feature.

**In-context elements (pulling toward cognition-in-context):**
- **Template loading into context**: Every command loads templates into the prompt as procedural instructions. The templates are not read from files as data (prosthetic) -- they are loaded as instructions that shape in-context generation (cognitive).
- **Single-agent, single-context model**: Unlike GSD (which spawns fresh-context agents that read files as their sole cognitive resource), Spec Kit uses one agent that loads artifacts into its accumulating context. There is no fresh-context mechanism.
- **No persistent state management**: No STATE.md, no agent-history.json, no working-memory files. The agent's working memory is its context window, not an external file.
- **No context budget management**: The framework does not estimate, monitor, or manage context utilization. It assumes the context window is sufficient for the command's needs.
- **Artifacts consumed in-context**: Each command's "Load context" step reads upstream artifacts into the prompt. The agent then reasons about them in-context. The artifacts are external storage, but the reasoning is internal.

**The hybrid model:**
The artifact cascade serves as a persistent external memory system, while templates and in-context reasoning serve as the processing system. This is analogous to a computer where files are on disk (persistent) but must be loaded into RAM (context) for processing. The framework does not attempt to distribute processing across files (no file-based reasoning, no agent-history tracking, no planning-by-writing) -- all reasoning happens in-context, informed by loaded external artifacts.

### What the Opposite Would Look Like
A cognition-in-context framework (Superpowers) would have no persistent artifact cascade. Skills would be loaded on demand as procedural instructions, and state would be tracked through in-context tools like TodoWrite. Each session would start fresh with no project memory. A prosthetic-cognition framework (GSD) would distribute cognitive functions across files (.planning/ as working memory, STATE.md as situation awareness, VERIFICATION.md as quality evaluation), spawn fresh-context agents that boot from file state, and treat files as the primary cognitive medium rather than the context window.

## Evidence

### Assumptions Explained
- **commands-fit-single-context-window** (`assumptions/spec-kit--agent-capability--commands-fit-single-context-window.md`): The theory predicts this assumption. If cognition is in-context (not distributed across files and agents), each command must fit within a single context window. The hybrid model works because artifacts are small enough to load into context alongside the template instructions.
- **no-subagent-orchestration-required** (`assumptions/spec-kit--agent-capability--no-subagent-orchestration-required.md`): The theory explains this -- a single agent with accumulating context processes loaded artifacts. No need for fresh-context agents because cognitive state accumulates in one context rather than being distributed across files.
- **constitution-as-ongoing-governance** (`assumptions/spec-kit--user-interaction--constitution-as-ongoing-governance.md`): The constitution is the most externalized cognitive artifact. It persists across features and sessions, providing governance memory that outlasts any single context.
- **agent-agnostic-uniform-capability** (`assumptions/spec-kit--agent-capability--agent-agnostic-uniform-capability.md`): The hybrid model must work across 28+ AI agents, all with different context window sizes and reasoning capabilities. The externalized artifacts provide a common memory substrate while each agent provides its own in-context processing.
- **linear-pipeline-is-optimal-process** (`assumptions/spec-kit--development-workflow--linear-pipeline-is-optimal-process.md`): The linear pipeline is the sequential processing order for the externalized artifact cascade. Each stage reads upstream artifacts, processes in-context, and writes the next artifact.

### Patterns Explained
- **artifact-cascade** (`patterns/spec-kit--organizational--artifact-cascade.md`): The primary externalization mechanism. The cascade (constitution -> spec -> plan -> tasks -> implementation) is a persistent chain of cognitive products where each constrains the next. This is the "disk storage" in the hybrid model.
- **constitution-as-cascade-anchor** (`patterns/spec-kit--organizational--constitution-as-cascade-anchor.md`): The constitution is the most persistent and authoritative externalized artifact. It anchors the entire cascade, providing stable reference principles that constrain all downstream artifacts.
- **template-before-generation** (`patterns/spec-kit--behavioral--template-before-generation.md`): Templates are loaded into context as procedural instructions. This is the "RAM loading" step in the hybrid model -- external artifacts are brought into the in-context processing space.
- **constitution-as-amortized-investment** (`patterns/spec-kit--economic--constitution-as-amortized-investment.md`): The constitution is a one-time externalization that is amortized across all features. Its economic value comes from persistence -- it is created once and loaded many times.
- **prerequisite-script-execution** (`patterns/spec-kit--behavioral--prerequisite-script-execution.md`): Scripts discover and prepare the external artifact context before each command. This is the "file discovery" mechanism that connects the external artifact system to the in-context processing system.
- **template-resolution-layering** (`patterns/spec-kit--organizational--template-resolution-layering.md`): Templates are resolved through a layered override system (project-local > presets > extensions > core). This is externalized procedure selection -- the processing instructions are determined by external configuration.

### Interceptions Explained
- **constitution-loading-in-plan** (`interceptions/spec-kit--attention-director--constitution-loading-in-plan.md`): Directs the agent to load the constitution into context during the plan stage. This is the hybrid model in action: an externalized artifact is loaded into context for in-context processing.
- **prerequisite-script-execution** (`interceptions/spec-kit--attention-director--prerequisite-script-execution.md`): Scripts discover external artifacts (FEATURE_DIR, SPEC_FILE, etc.) and make them available for context loading. This bridges the external and in-context cognitive systems.
- **template-resolution-precedence** (`interceptions/spec-kit--priority-override--template-resolution-precedence.md`): The resolution priority (project-local > presets > extensions > core) determines which external artifacts are loaded into context. This is externalized precedence -- the priority ordering itself is stored in the filesystem structure.
- **read-only-analysis** (`interceptions/spec-kit--behavioral-guardrail--read-only-analysis.md`): The analyze command reads external artifacts but cannot modify them. This separates the externalized memory system (read-only) from the in-context processing system (read-write within context).
- **extension-hook-checking** (`interceptions/spec-kit--attention-director--extension-hook-checking.md`): Extension hooks are externalized in extensions.yml and loaded into the command processing flow. This is externalized pipeline behavior that modifies in-context processing.

## Explanatory Power

### What This Theory Predicts
1. **No fresh-context-per-agent mechanism**: If cognition is hybrid (not purely prosthetic), there should be no architectural mechanism for spawning fresh agents. Confirmed -- single-agent, single-context model.
2. **No context budget management**: If the framework assumes artifacts fit in context, there should be no context monitoring or budget estimation. Confirmed -- no context management found.
3. **Artifacts should be structured for in-context consumption**: Since artifacts are loaded into context, they should be sized and structured for prompt consumption (markdown, sections, readable). Confirmed -- all artifacts are markdown with clear section structure.
4. **Cross-session persistence should be file-based**: Since external artifacts survive sessions, the framework should have a persistent file structure that grows with the project. Confirmed -- the `.specify/memory/` directory and per-feature artifact directories persist across sessions.
5. **No in-context state management tools**: If external artifacts handle persistence and in-context reasoning handles processing, there should be no in-context state tools (no TodoWrite-like mechanisms). Confirmed -- no in-context state tracking tools found or referenced.

### Predictions Confirmed
- Single-agent model, no fresh-context mechanism (prediction 1).
- No context budget estimation, monitoring, or management (prediction 2).
- All artifacts are markdown, structured with clear headings for in-context readability (prediction 3).
- `.specify/memory/` and `specs/[###-feature]/` provide persistent file structure (prediction 4).
- No in-context state management tools referenced or used (prediction 5).

### Predictions Not Yet Tested
- **Context window will become the bottleneck for complex features**: If the framework loads upstream artifacts into context, large features with extensive specifications, plans, and task lists may exceed context capacity. Measuring artifact sizes for complex real-world projects would reveal whether the hybrid model scales.
- **The hybrid model will perform differently across context window sizes**: Agents with larger context windows should handle complex features better because they can load more artifacts simultaneously. Testing across agents with 32K, 128K, and 200K context windows would quantify this sensitivity.
- **The lack of working memory externalization will cause information loss between sessions**: Without STATE.md or agent-history.json, the agent has no record of what happened in previous sessions beyond what is in the persistent artifacts. If a user partially completes a planning session and returns later, the agent must reconstruct context from artifacts alone. Testing with interrupted workflows would reveal the information loss.
- **The artifact cascade will produce better cross-feature consistency than purely in-context approaches**: Because the constitution and specification artifacts persist across features, different features should be more architecturally consistent than in frameworks where each session starts fresh. Comparing architectural consistency across Spec Kit, Superpowers, and GSD projects would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly cognition-in-context | Skills loaded on demand, TodoWrite for ephemeral state, no persistent artifacts, no artifact cascade, each session starts fresh |
| Get-Shit-Done | Strongly prosthetic-cognition | .planning/ as externalized cognitive architecture, 6 files with distinct cognitive roles, fresh-context agents boot from files, mandatory-initial-read, no in-context state tools |
| Spec Kit | Moderate hybrid | Artifact cascade as persistent memory, templates loaded into context as procedural cognition, single-agent model, no context management, no working memory externalization |

## Interactions With Other Theories

The externalization theory provides the cognitive infrastructure for all other theories. It enables the **quality theory** -- specification-process-correctness depends on externalized artifacts (spec.md, plan.md) that can be cross-checked by the analyze command. Without externalized artifacts, quality checking would be limited to in-context review. It supports the **specification theory** -- the artifact cascade IS the structured translation chain. Each command reads upstream artifacts (external) and produces downstream artifacts (external), with the translation happening in-context. It shapes the **compliance theory** -- templates are externalized compliance scaffolds loaded into context. Constitution compliance is checked by loading the externalized constitution into context alongside the plan. It interacts with the **autonomy theory** -- externalized artifacts make stage-boundary oversight effective because the human can review persistent artifacts between stages. Without externalization, the human would need to review transient in-context state. It is consistent with the **error theory** -- the hybrid model does not address context rot (an architectural error model) or rationalization (a psychological error model); it addresses cognitive generation biases through template loading (a cognitive correction model). It enables the **novelty theory** -- the uniform pipeline structure is mirrored in the uniform artifact structure (same files for every feature), and the cross-artifact analysis can be applied uniformly because artifacts follow predictable templates.
