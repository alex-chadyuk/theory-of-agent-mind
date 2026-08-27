# Pattern: Parallel Safety Via Context Isolation

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: parallel-safety
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md
- **Lines**: 8-14
- **Quote**:
> - The Blind Hunter subagent receives NO project context -- diff only.
> - The Edge Case Hunter subagent receives diff and project read access.
> - The Acceptance Auditor subagent receives diff, spec, and context docs.

### Additional Occurrences

**Review subagents launched "without conversation context" -- isolation at spawn:**
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 16
> 2. Launch parallel subagents without conversation context.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 24-25
> Launch three subagents without conversation context. If no sub-agents are available, generate three review prompt files in `{implementation_artifacts}` -- one per reviewer role below -- and HALT. Ask the human to run each in a separate session (ideally a different LLM) and paste back the findings.

**One-shot review -- single subagent with no conversation context:**
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, Lines 21
> Invoke the `bmad-review-adversarial-general` skill in a subagent with the changed files. The subagent gets NO conversation context -- to avoid anchoring bias.

**Party Mode -- each agent as independent subagent:**
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 8-9
> Facilitate roundtable discussions where BMAD agents participate as **real subagents** -- each spawned independently via the Agent tool so they think for themselves. You are the orchestrator: you pick voices, build context, spawn agents, and present their responses. In the default subagent mode, never generate agent responses yourself -- that's the whole point.

- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 12-13
> The whole point of party mode is that each agent produces a genuinely independent perspective. When one LLM roleplays multiple characters, the "opinions" tend to converge and feel performative. By spawning each agent as its own subagent process, you get real diversity of thought -- agents that actually disagree, catch things the others miss, and bring their authentic expertise to bear.

**Party Mode -- spawn all agents in parallel:**
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 85
> **Spawn all agents in parallel** -- put all Agent tool calls in a single response so they run concurrently.

**Party Mode -- solo mode as acknowledged degradation:**
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 19
> `--solo` -- Run without subagents. Instead of spawning independent agents, roleplay all selected agents yourself in a single response. This is useful when subagents aren't available, when speed matters more than independence, or when the user just prefers it. Announce solo mode on activation so the user knows responses come from one LLM.

**Sprint planning -- parallel story work supported but not default:**
- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, Lines 262-263
> 2. **Sequential Default**: Stories are typically worked in order, but parallel work is supported
> 3. **Parallel Work Supported**: Multiple stories can be `in-progress` if team capacity allows

**Subagent failure isolation -- failed layers do not contaminate others:**
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 27-28
> 3. **Subagent failure handling**: If any subagent fails, times out, or returns empty results, append the layer name to `{failed_layers}` (comma-separated) and proceed with findings from the remaining layers.

## Pattern Description

BMAD achieves safe parallelism through strict context isolation: when multiple agents operate concurrently, each receives a deliberately restricted and independent context, preventing cross-contamination of reasoning, anchoring bias, and cascading failures. This pattern appears in three distinct forms:

1. **Information-asymmetric parallel review**: The three code review subagents receive different subsets of information (diff only; diff + project; diff + spec + context) and operate in parallel without shared state. Each agent's restricted view forces a different analytical perspective, and no agent can anchor on another's findings.

2. **Independent-perspective roundtable**: Party Mode spawns each agent as a separate subagent process precisely because "when one LLM roleplays multiple characters, the 'opinions' tend to converge." Process isolation is the mechanism that produces genuine diversity of thought.

3. **Failure-isolated concurrency**: When subagents run in parallel, a failure in one does not affect the others. Failed layers are tracked but do not prevent the remaining layers from completing. This is explicit -- the `failed_layers` variable records which layers failed without triggering a cascading abort.

The common principle across all three forms: parallelism is safe because each concurrent process is isolated -- isolated in information, isolated in reasoning context, and isolated in failure behavior.

## Underlying Theory

LLMs operating within a shared context tend toward convergence. This manifests as:
- **Anchoring bias**: A reviewer who can see the implementer's reasoning will anchor on it rather than evaluating independently
- **Opinion convergence**: A single LLM roleplaying multiple characters will produce perspectives that "feel performative" and converge toward the same conclusions
- **Cascading failure**: A concurrent process that shares state with others can propagate errors

Isolation is the structural answer to all three problems. By spawning independent processes with controlled (often asymmetric) context, the framework converts a shared-context convergence risk into an isolated-context diversity guarantee. This is analogous to process isolation in operating systems: each process has its own address space, preventing one process's failures or corruption from affecting others.

## Mechanism

### Structure
The pattern has a consistent structure across all instances:
1. An **orchestrator** decides which agents to spawn and what context each receives
2. **Agents are spawned in parallel** as independent subagent processes
3. Each agent receives a **deliberately restricted context** (never the full shared context)
4. Agents produce findings/perspectives **independently**
5. The orchestrator **collects and presents** results without blending or summarizing

### Enforcement
- "NO conversation context" -- explicit stripping of shared state for review subagents
- Information access specified per agent role -- Blind Hunter gets diff only, Edge Case Hunter gets diff + project, etc.
- "never generate agent responses yourself" -- Party Mode bans the orchestrator from simulating agent output
- Process-level isolation via subagent spawning -- not role-play, not function calls, but actual separate LLM processes
- Failed layers tracked but do not block other layers -- failure isolation is explicit

### Variations

| Context | Isolation Type | Parallel Scope | Failure Mode |
|---------|---------------|----------------|--------------|
| Code review (full) | Information-asymmetric | 3 subagents, parallel spawn | Track failed_layers, proceed |
| Code review (one-shot) | Context-stripped | 1 subagent, no conversation context | Fallback to prompt file |
| Party Mode (default) | Process-isolated | 2-4 subagents, parallel spawn | Present weak responses, let user decide |
| Party Mode (solo) | Degraded (no isolation) | Single process, acknowledged convergence risk | Announced to user |
| Sprint stories | Work-scope-isolated | Multiple stories in-progress | Independent story files |

The solo mode in Party Mode is particularly revealing: it is presented as a degradation, not an alternative. The framework explicitly warns that solo mode sacrifices independence for speed, and requires announcing this to the user so they know the responses come from one LLM. This confirms that isolation is the desired state and convergence is the acknowledged risk.

## Cross-References

### Relies On Assumptions
- Single-LLM opinions converge (bmad--llm-behavior--single-llm-opinions-converge) -- the foundational assumption that isolation addresses
- Code review requires adversarial independence (bmad--development-workflow--code-review-requires-adversarial-independence)
- Subagent spawning as primitive (bmad--agent-capability--subagent-spawning-as-primitive) -- the mechanism that enables process isolation
- Model-agnostic with implicit tiers (bmad--llm-behavior--model-agnostic-with-implicit-tiers) -- all models assumed capable of independent analysis

### Protected By Interceptions
- "NO conversation context" as anti-anchoring interception
- "never generate agent responses yourself" as anti-convergence interception
- `failed_layers` tracking as failure-isolation interception
- Information access restrictions per reviewer role as context-control interception

### Composes With Patterns
- Parallel review layers (bmad--organizational--parallel-review-layers) -- the primary consumer of this safety pattern
- Perspective-taking roundtable (bmad--cognitive--perspective-taking-roundtable) -- Party Mode's use of isolated perspectives
- Anti-bias protocol (bmad--cognitive--anti-bias-protocol) -- isolation prevents anchoring bias
- HALT-condition escalation (bmad--cognitive--halt-condition-escalation) -- the terminal fallback when isolation cannot be maintained
- Graceful degradation for tool failures (bmad--threat-model--graceful-degradation-for-tool-failures) -- prompt file fallback when subagents are unavailable

### Instances Across Frameworks
- **Get-Shit-Done**: file-ownership-for-parallel-execution achieves isolation through artifact-level partitioning (each agent owns different files); BMAD's context-level isolation is more granular (same artifact, different views)
- **Superpowers**: controller-worker-with-context-isolation uses a similar spawn-with-restricted-context pattern but does not implement information asymmetry across parallel workers
- **Spec-Kit**: user-story-parallel-decomposition allows parallel execution but provides no isolation mechanism -- stories are assumed independent by construction
- BMAD's information-asymmetric isolation (same input, different views) is unique across all analyzed frameworks

### Theory Linkage
- Process isolation as applied to LLM reasoning (address-space analogy)
- Information asymmetry as a forcing function for analytical diversity
- Convergence as the default failure mode of shared-context parallelism
- Party Mode's explicit theory: process isolation produces "real diversity of thought" vs. "performative" role-play convergence
