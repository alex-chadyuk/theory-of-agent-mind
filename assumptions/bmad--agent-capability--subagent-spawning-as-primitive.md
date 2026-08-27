# Assumption: Subagent Spawning Is a Universally Available Primitive

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 6-8
- **Quote**:
> Facilitate roundtable discussions where BMAD agents participate as **real subagents** — each spawned independently via the Agent tool so they think for themselves. You are the orchestrator: you pick voices, build context, spawn agents, and present their responses.

### Supporting Evidence
- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 85
> **Spawn all agents in parallel** — put all Agent tool calls in a single response so they run concurrently.

- **File**: src/core-skills/bmad-distillator/SKILL.md, Lines 40-48
> Spawn one subagent using `agents/distillate-compressor.md` with all source file paths. ... Spawn one compressor subagent per group from the analysis output.

- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 17-18
> Launch parallel subagents without conversation context. If subagents are not available, generate prompt files in `{implementation_artifacts}` — one per reviewer role below — and HALT.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, Lines 27
> Hand `{spec_file}` to a sub-agent/task and let it implement. If no sub-agents are available, implement directly.

## The Assumption

BMAD assumes that the runtime environment provides a subagent spawning primitive (the "Agent tool") that can create independent LLM instances with isolated context windows, run them in parallel, and collect their outputs. This is the default execution model for Party Mode, code review, distillation, and implementation. The framework treats subagent spawning as the expected capability, with direct execution as a graceful degradation fallback.

## Why This Is an Assumption

Subagent spawning is not a universal LLM capability. Most LLM interfaces (ChatGPT, raw API calls, many IDE integrations) do not support spawning independent child processes. The Agent tool is specific to certain platforms (Claude Code, Cursor with agent support). A framework that made the opposite assumption would design for single-LLM execution as the primary path and treat multi-agent orchestration as an optional enhancement, rather than building the entire Party Mode and code review architecture around parallel subagent spawning with fallback degradation.

## Implications

The framework builds multi-agent architectures (Party Mode roundtables, 3-layer parallel code review, fan-out distillation) as first-class workflows. When subagents are unavailable, the fallback paths are notably weaker: Party Mode's --solo flag explicitly warns that "opinions tend to converge"; code review falls back to generating prompt files for manual execution in separate sessions; the distillator's round-trip validation "cannot be performed" without subagents. This creates a two-tier experience where the full framework is only accessible on platforms with subagent support.

## Dependencies and Conflicts

### Depends On
- Platform provides an "Agent tool" API for spawning isolated LLM instances
- Subagents can be spawned in parallel within a single response
- Each subagent gets its own context window independent of the orchestrator

### Conflicts With
- Frameworks designed for single-context-window execution (e.g., simple prompt chains)
- superpowers--agent-capability--subagent-spawning-as-primitive (similar assumption, different framework)

### Related Patterns
- Party Mode multi-agent roundtable
- 3-layer parallel code review (Blind Hunter, Edge Case Hunter, Acceptance Auditor)
- Fan-out distillation with merge compressor

### Related Interceptions
- Solo mode flag as interception against missing subagent capability
- "Generate prompt files and HALT" as manual fallback interception

### Theory Linkage
- Independent thinking through isolated context windows prevents opinion convergence
