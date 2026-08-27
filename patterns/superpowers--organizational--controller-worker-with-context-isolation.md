# Pattern: Controller-Worker with Context Isolation

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/subagent-driven-development/SKILL.md
- **Lines**: 10-11
- **Quote**:
> **Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history -- you construct exactly what they need. This also preserves your own context for coordination work.

### Additional Occurrences

**Dispatching-parallel-agents identical principle** (skills/dispatching-parallel-agents/SKILL.md, lines 10-11):
> You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history -- you construct exactly what they need.

**Controller reads plan once, provides full text** (skills/subagent-driven-development/SKILL.md, line 61):
> "Read plan, extract all tasks with full text, note context, create TodoWrite"

**Never make subagent read plan file** (skills/subagent-driven-development/SKILL.md, line 243):
> - Make subagent read plan file (provide full text instead)

**Controller constructs context** (skills/subagent-driven-development/SKILL.md, lines 217-218):
> - Controller curates exactly what context is needed
> - Subagent gets complete information upfront

**Implementer prompt structure** (skills/subagent-driven-development/implementer-prompt.md, lines 9-16):
> ```
>     You are implementing Task N: [task name]
>
>     ## Task Description
>     [FULL TEXT of task from plan - paste it here, don't make subagent read file]
>
>     ## Context
>     [Scene-setting: where this fits, dependencies, architectural context]
> ```

**Spec reviewer distrust of reports** (skills/subagent-driven-development/spec-reviewer-prompt.md, lines 22-24):
> ## CRITICAL: Do Not Trust the Report
> The implementer finished suspiciously quickly. Their report may be incomplete, inaccurate, or optimistic. You MUST verify everything independently.

**Model tiering** (skills/subagent-driven-development/SKILL.md, lines 87-101):
> ## Model Selection
> Use the least powerful model that can handle each role to conserve cost and increase speed.
>
> **Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): use a fast, cheap model.
> **Integration and judgment tasks** (multi-file coordination, pattern matching, debugging): use a standard model.
> **Architecture, design, and review tasks**: use the most capable available model.

**Status reporting protocol** (skills/subagent-driven-development/SKILL.md, lines 102-118):
Workers report status (DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED) to the controller, which determines the next action.

**Parallel dispatch constraints** (skills/dispatching-parallel-agents/SKILL.md, lines 36-45):
> **Use when:**
> - 3+ test files failing with different root causes
> - Each problem can be understood without context from others
> - No shared state between investigations
>
> **Don't use when:**
> - Failures are related
> - Agents would interfere with each other

**SDD never list** (skills/subagent-driven-development/SKILL.md, line 240):
> - Dispatch multiple implementation subagents in parallel (conflicts)

**Failed subagent handling** (skills/subagent-driven-development/SKILL.md, lines 261-263):
> **If subagent fails task:**
> - Dispatch fix subagent with specific instructions
> - Don't try to fix manually (context pollution)

## Pattern Description

The framework implements a strict controller-worker architecture where the controller (the primary session agent) orchestrates work by dispatching isolated subagents (workers) with precisely crafted context. The design enforces three invariants:

1. **Workers never inherit session context**: The controller constructs exactly what each worker needs. Workers do not read plan files, access conversation history, or share state with each other.
2. **The controller never does worker-level work**: When a subagent fails, the controller dispatches a new fix subagent rather than fixing manually. "Don't try to fix manually (context pollution)" -- the controller's context must remain clean for coordination.
3. **Workers report structured status to the controller**: Four status codes (DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED) with differentiated controller responses.

The architecture separates concerns by cognitive mode: the controller handles planning, coordination, and context curation. Workers handle implementation, review, and testing. Reviewers handle verification. Each role gets only the context relevant to its task.

Model tiering reinforces the separation: cheap models for mechanical implementation, capable models for architecture and review. The controller determines the model based on task complexity signals (number of files, integration requirements, judgment needs).

## Underlying Theory

LLM context windows are finite and pollutable. When an agent accumulates conversation history, tool outputs, and intermediate reasoning, its effective capability degrades. The framework addresses this with architectural separation:

- The controller's context stays lean because it never does implementation work
- Workers start fresh with only task-relevant context, eliminating noise from prior tasks
- Reviewers get only implementation output, preventing bias from seeing the implementer's reasoning process

The "Don't try to fix manually (context pollution)" rule reveals the deeper insight: the controller's context is a shared resource that must be protected. If the controller descends into implementation details to fix a failed task, its subsequent coordination decisions will be polluted by those details.

Context isolation also enables model tiering: because workers receive precisely crafted prompts, cheaper models can handle them. The controller's curation work (extracting tasks, providing context) amortizes into better worker performance.

Without this pattern, a single agent would accumulate context from all tasks, degrading its performance on later tasks. Workers would make decisions based on irrelevant history. The controller would lose its coordination perspective by getting mired in implementation details.

## Mechanism

### Structure
The controller-worker cycle:
1. Controller reads plan, extracts all tasks with full text and context
2. Per task:
   a. Controller constructs implementer prompt (full task text + scene-setting context)
   b. Controller selects model based on task complexity
   c. Controller dispatches implementer subagent
   d. Implementer reports status (DONE/DONE_WITH_CONCERNS/NEEDS_CONTEXT/BLOCKED)
   e. Controller handles status (proceed/provide context/re-dispatch/escalate)
   f. Controller dispatches spec reviewer (different subagent)
   g. Controller dispatches code quality reviewer (different subagent)
3. After all tasks: Controller dispatches final reviewer

The controller NEVER does steps 2c-2g itself. It orchestrates, it does not implement or review.

### Enforcement
- "They should never inherit your session's context or history" (stated as principle)
- "Make subagent read plan file (provide full text instead)" in Never list
- "Don't try to fix manually (context pollution)" in Never list
- "Dispatch multiple implementation subagents in parallel (conflicts)" in Never list
- Prompt templates enforce context structure (implementer-prompt.md, spec-reviewer-prompt.md)
- Status codes formalize the communication protocol

### Variations
- **SDD (sequential)**: One implementer at a time, sequential task execution, two-stage review
- **Parallel dispatch**: Multiple independent workers simultaneously, integration after all complete
- **Review dispatch**: Separate subagents for spec compliance and code quality (never the same agent)

The parallel dispatch variation relaxes the sequential constraint but adds its own: "No shared state between investigations." Parallel workers must be truly independent -- different files, different subsystems, different root causes.

## Cross-References

### Relies On Assumptions
- LLM context windows are finite and pollutable
- Performance degrades with accumulated irrelevant context
- Context curation by the controller amortizes into better worker performance
- Model capability can be matched to task complexity for cost optimization

### Protected By Interceptions
- "Make subagent read plan file" in Never list (behavioral guardrail)
- "Don't try to fix manually" in Never list (behavioral guardrail)
- "Dispatch multiple implementation subagents in parallel" in Never list (behavioral guardrail)
- "Do Not Trust the Report" (spec reviewer distrust principle)

### Composes With Patterns
- Pipeline with hard gates (the review gates are part of the per-task pipeline)
- Two-stage review (spec then quality, both dispatched as separate workers)
- Verify-before-claim (reviewers verify implementer claims)
- Uncertainty escalation (BLOCKED/NEEDS_CONTEXT statuses flow from worker to controller)
- Read-before-write (controller reads plan before dispatching any worker)

### Instances Across Frameworks
None analyzed yet.
