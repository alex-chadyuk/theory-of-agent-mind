# Assumption: Model Capability Tiers Map Reliably to Task Complexity Categories

## Metadata
- **Framework**: superpowers
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 87-101
- **Quote**:
> ## Model Selection
>
> Use the least powerful model that can handle each role to conserve cost and increase speed.
>
> **Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): use a fast, cheap model. Most implementation tasks are mechanical when the plan is well-specified.
>
> **Integration and judgment tasks** (multi-file coordination, pattern matching, debugging): use a standard model.
>
> **Architecture, design, and review tasks**: use the most capable available model.
>
> **Task complexity signals:**
> - Touches 1-2 files with a complete spec → cheap model
> - Touches multiple files with integration concerns → standard model
> - Requires design judgment or broad codebase understanding → most capable model

### Supporting Evidence
- **File**: skills/subagent-driven-development/SKILL.md, lines 112-118 — Escalation uses model tier as a variable: "**BLOCKED:** The implementer cannot complete the task. Assess the blocker: ...2. If the task requires more reasoning, re-dispatch with a more capable model."
- **File**: skills/subagent-driven-development/SKILL.md, lines 204 — Subagents follow TDD "naturally" — assumes even cheap models can do TDD.
- **File**: skills/subagent-driven-development/implementer-prompt.md, lines 57-72 — Escalation protocol: "It is always OK to stop and say 'this is too hard for me.' Bad work is worse than no work. You will not be penalized for escalating."

## The Assumption

The framework assumes a three-tier model capability hierarchy (cheap/standard/capable) that maps reliably to three task complexity categories (mechanical/integration/architecture). It assumes these mappings are predictable from task characteristics: file count, spec completeness, and judgment requirements serve as reliable proxies for the model capability needed. When a task fails, the escalation path is to re-dispatch with a higher-tier model, implying that model capability is the primary bottleneck (not task specification quality, context adequacy, or tool availability).

## Why This Is an Assumption

The mapping between task characteristics and required model capability is empirically uncertain. A "mechanical" task touching 1-2 files might require subtle understanding of type systems, error handling patterns, or API contracts that a cheap model handles poorly. A "design" task might have a clear best approach that a cheap model could identify. The three-tier model (cheap/standard/capable) assumes discrete capability levels, but actual model capabilities are continuous and vary across dimensions (code generation, reasoning, instruction following) in non-uniform ways. The escalation heuristic ("if stuck, use a bigger model") assumes capability is the bottleneck, but failure might be due to ambiguous specs, missing context, or task decomposition problems that a more capable model would also struggle with.

## Implications

The model tiering assumption enables a cost optimization strategy: use cheap models for most implementation tasks (which the framework claims are "mechanical when the plan is well-specified") and reserve expensive models for review and design. This creates an economic model where the SDD pipeline's high subagent count (3+ per task) is offset by using cheaper models for implementation. The escalation path (cheap → standard → capable → break task → escalate to human) provides a systematic approach to failure but may misdiagnose the cause: repeatedly re-dispatching with more capable models when the real issue is a poorly specified task wastes resources. The framework partially mitigates this by including "if the plan itself is wrong, escalate to the human" as a final option.

## Dependencies and Conflicts

### Depends On
- Platform exposes model selection per subagent invocation
- Three-tier capability hierarchy actually exists and is meaningful
- Task complexity is assessable from file count and spec characteristics
- Cheap models can reliably do TDD and follow implementation prompts

### Conflicts With
- Uniform-model environments where all subagents use the same model
- Task difficulty that doesn't correlate with file count (subtle 1-file bugs requiring deep reasoning)
- Models where "cheap" and "capable" labels don't map to consistent capability differences

### Related Patterns
- Escalation (model tier as escalation variable)
- Fan-out-fan-in (different model tiers for different roles)

### Related Interceptions
- "It is always OK to stop and say 'this is too hard for me'" — enables cheap model to self-assess and escalate
- "Never ignore an escalation or force the same model to retry without changes" — prevents wasted re-dispatch
