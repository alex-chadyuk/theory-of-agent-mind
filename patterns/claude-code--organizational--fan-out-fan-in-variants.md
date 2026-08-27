# Pattern: Fan-Out / Fan-In Variants

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: fan-out/fan-in
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-batch-slash-command.md
- **Lines**: 54-68
- **Quote**:
> Once the plan is approved, spawn one background agent per work unit using the Agent tool. **All agents must use `isolation: "worktree"` and `run_in_background: true`.** Launch them all in a single message block so they run in parallel.

### Additional Occurrences

**Simplify skill parallel agents** (system-prompts/skill-simplify.md, lines 18):
> Use the Agent tool to launch all three agents concurrently in a single message. Pass each agent the full diff so it has the complete context.

**Plan mode parallel exploration** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 30-33):
> Launch up to N Explore agents IN PARALLEL (single message, multiple tool calls) to efficiently explore the codebase.
> - Use 1 agent when the task is isolated to known files
> - Use multiple agents when: the scope is uncertain, multiple areas of the codebase are involved

**Plan mode parallel design** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 39-40):
> Launch Plan agent(s) to design the implementation based on the user's intent... You can launch up to N agent(s) in parallel.

**Batch progress tracking** (system-prompts/agent-prompt-batch-slash-command.md, lines 73-81):
> After launching all workers, render an initial status table...
> As background-agent completion notifications arrive, parse the `PR: <url>` line from each agent's result and re-render the table

## Pattern Description

Claude Code implements fan-out/fan-in at three distinct scales and with different structural constraints. Each variant shares the same core structure (parallel spawn, single-message launch, coordinator waits, fan-in on results) but differs in isolation, scope, and result synthesis:

**Variant 1: Simplify skill (3 parallel review agents)**
- Fan-out: 3 agents (reuse, quality, efficiency), all receiving the same full diff
- Isolation: none (agents share context; no worktree isolation)
- Fan-in: coordinator aggregates findings and fixes each issue
- Scale: post-implementation, per-change

**Variant 2: Plan mode (N parallel Explore + N parallel Plan agents)**
- Fan-out phase 1: up to N Explore agents, each with a different search focus
- Fan-out phase 2: up to N Plan agents, each with a different design perspective
- Isolation: none (read-only agents; no writes to conflict)
- Fan-in: coordinator synthesizes in Phase 3 (read critical files, resolve questions)
- Scale: pre-implementation, per-planning-session

**Variant 3: Batch /batch command (5-30 parallel worker agents)**
- Fan-out: 5-30 workers, each with a fully-specified independent unit
- Isolation: full git worktree isolation (`isolation: "worktree"`)
- Fan-in: coordinator tracks via status table, parses `PR: <url>` from each result
- Scale: codebase-wide, per large change

## Underlying Theory

The three variants address different types of work decomposition:
- **Simplify**: Fixed decomposition into three analytical dimensions (reuse, quality, efficiency). The dimensions are orthogonal; each agent needs the same context (the full diff).
- **Plan mode**: Dynamic decomposition into search areas (explore) and design perspectives (plan). The coordinator determines how many agents to launch based on task complexity.
- **Batch**: Structural decomposition into independent units. Independence is a hard requirement (no shared state); worktree isolation enforces it physically.

In all variants, the single-message launch constraint ensures all agents start simultaneously. Sequential spawning would introduce ordering biases (the second agent's work influenced by knowing the first is in flight) and unnecessary latency.

## Mechanism

### Structure
Common pattern:
1. Coordinator decomposes work into N independent units
2. All N agents launched in a single message (parallel start)
3. Coordinator waits (status-not-guess rule; does not fabricate results)
4. N completion notifications arrive as user-role messages
5. Coordinator synthesizes/aggregates results

Variant-specific structure:
- **Simplify**: fixed N=3; agents receive same input (diff); output is findings list; synthesis is fix-each-issue
- **Plan mode explore**: variable N (1 to max); agents receive different search focuses; output is exploration report; synthesis is understanding + context for Phase 2
- **Plan mode design**: variable N (1 to max); agents receive different perspectives; output is plan; synthesis is Phase 3 review
- **Batch**: variable N (5-30); agents receive independent task specs; output is `PR: <url>` line; synthesis is status table

### Enforcement
- "Launch them all in a single message block so they run in parallel" — mandatory single-message launch
- Batch: `isolation: "worktree"` and `run_in_background: true` are required flags
- Status-not-guess rule prevents coordinator from fabricating results mid-wait
- Workers in batch: no further sub-agent spawning (no recursive fan-out)

### Variations
- Simplify: fixed three-way split with identical input
- Plan exploration: variable-N with differentiated search focuses
- Plan design: variable-N with differentiated analytical perspectives
- Batch: variable N (5-30) with full worktree isolation and structured reporting protocol

## Cross-References

### Relies On Assumptions
- Work can be decomposed into independent units that benefit from parallel execution
- A coordinator's context is sufficient to write fully-specified prompts for each unit
- Completion notifications are reliable and timely (coordinator can wait)
- For batch: codebase changes can be decomposed into units that are independently implementable in isolated worktrees

### Protected By Interceptions
- Single-message launch mandate prevents sequential anchoring
- Workers prohibited from spawning further sub-agents (prevents recursive fan-out)
- Status-not-guess rule prevents coordinator from fabricating results before notifications arrive
- Worktree isolation prevents shared-state conflicts between batch workers

### Composes With Patterns
- parallel-safety (worktree isolation is how parallel safety is achieved in batch)
- artifact-cascade (coordinator's plan artifact feeds each worker's prompt)
- never-delegate-understanding (each worker's prompt must prove coordinator understood)

### Instances Across Frameworks
- **BMAD**: parallel-review-layers uses parallel agents for adversarial review with deliberate information asymmetry
- **Get-Shit-Done**: fan-out-fan-in-research spawns parallel research agents
- Claude Code implements the pattern at three distinct scales with different isolation and synthesis mechanisms; no other framework offers this range of variants
