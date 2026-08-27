# Pattern: Parallelization ROI Model

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/tool-description-bash-parallel-commands.md
- **Lines**: 1
- **Quote**:
> If the commands are independent and can run in parallel, make multiple ${BASH_TOOL_NAME} tool calls in a single message. Example: if you need to run "git status" and "git diff", send a single message with two ${BASH_TOOL_NAME} tool calls in parallel.

### Additional Occurrences

**Plan mode fan-out: parallel Explore then parallel Plan** (framework report, knowledge-base/frameworks/claude-code.md):
> In 5-phase plan mode, the main agent spawns parallel Explore agents (up to a configurable maximum) for codebase exploration, then parallel Plan agents for design from different perspectives, before synthesizing and presenting the plan.

**/batch: up to 30 parallel workers in isolated worktrees** (agent-prompt-batch-slash-command.md, lines 56-57):
> Once the plan is approved, spawn one background agent per work unit using the Agent tool. **All agents must use `isolation: "worktree"` and `run_in_background: true`.** Launch them all in a single message block so they run in parallel.

**Simplify skill: 3 parallel review agents** (skill-simplify.md, lines 18-19):
> Use the ${AGENT_TOOL_NAME} tool to launch all three agents concurrently in a single message. Pass each agent the full diff so it has the complete context.

**Agent tool: parallel launch requirement** (tool-description-agent-usage-notes.md, lines 33):
> If the user specifies that they want you to run agents "in parallel", you MUST send a single message with multiple ${TOOL_OBJECT} tool use content blocks.

**Fork cache sharing** (system-prompt-fork-usage-guidelines.md, lines 14):
> Forks are cheap because they share your prompt cache. Don't set `model` on a fork — a different model can't reuse the parent's cache.

**No-poll discipline** (tool-description-bash-sleep-no-polling-background-tasks.md, line 6):
> If waiting for a background task you started with `run_in_background`, you will be notified when it completes — do not poll.

**Explore agent efficiency directive** (agent-prompt-explore.md, lines 58-59):
> Wherever possible you should try to spawn multiple parallel tool calls for grepping and reading files

## Pattern Description

The framework's parallelization investment operates at four distinct scales, each with different ROI characteristics:

**Scale 1 — Tool call level**: Multiple independent Bash/Read/Grep calls in one message. Lowest overhead, zero orchestration cost, directly reduces latency for I/O-bound operations. Examples: parallel git status + git diff; parallel file reads; parallel searches.

**Scale 2 — Fork level**: Parent forks itself to handle independent research questions. Forks share the parent's prompt cache, making them cheap even at large context sizes. The `model` must not be set on forks (different model breaks cache sharing). No-poll discipline: parent continues other work; fork completion arrives as a notification.

**Scale 3 — Sub-agent level (plan mode)**: Multiple parallel Explore agents (Haiku, cheap) for broad coverage, then multiple parallel Plan agents for architectural perspectives. Two-phase fan-out maximizes coverage while separating cheap-model from full-model expenditure.

**Scale 4 — Worker level (/batch)**: 5–30 parallel worker agents in isolated git worktrees. Worktree isolation removes shared-state conflicts. All workers launched in a single message. Background execution with completion notification tracking via status table. The coordinator does not poll — it tracks via incoming PR URL reports.

The framework's no-polling discipline is an explicit economic constraint: sleeping or polling a background task wastes tokens and time without producing information. The notification-based model turns parallel execution into a genuinely non-blocking operation.

## Underlying Theory

The framework's implicit claim: **in a task structure where work units are independent, the ROI of parallelization scales with unit count — and the cost of not parallelizing is paid in wall-clock time without any quality benefit**.

The framework applies this claim at every scale:
- If two bash commands are independent, running them sequentially doubles latency for no gain
- If five codebase questions are independent, running Explore agents serially quintiples latency for no gain
- If 20 module refactors are independent, running workers serially makes a 2-hour job 40 hours

The qualification "independently implementable in isolated git worktrees" is the economic gating criterion for /batch: before parallelization can be exploited, the work must actually be independent. The Research phase in /batch exists specifically to establish this — paying up-front investigation cost to unlock downstream parallelization savings.

The fork cache-sharing optimization reveals an additional dimension: not all parallel strategies have the same overhead. Forks are cheap because they inherit context; fresh agents (with subagent_type) are expensive because they need full briefing. The framework distinguishes these and prescribes forks for research parallelization precisely because the overhead is lower.

## Mechanism

### Structure
- **Dependency test**: Is this work unit's output required before another can start? If no → parallelize.
- **Scale selection**: Bash tool calls (lowest overhead) → forks (medium overhead, cheap via cache) → typed sub-agents (medium overhead, Haiku for search) → background workers (highest overhead, worktree isolation required)
- **Launch discipline**: All parallel units in a single message — not sequential calls that happen to be fast
- **No-poll discipline**: After launch, do NOT sleep or check progress; continue other work; await notification
- **Completion tracking**: /batch coordinator maintains a status table, updating on each notification

### Enforcement
- "MUST send a single message with multiple tool use content blocks" for parallel agents
- "Wherever possible you should try to spawn multiple parallel tool calls" (Explore agent directive)
- "All agents must use `isolation: 'worktree'` and `run_in_background: true`" (/batch workers)
- "Do not poll" — explicit prohibition in bash tool description
- Fork model restriction: "Don't set `model` on a fork — a different model can't reuse the parent's cache"

### Variations
- **Sequential with `&&`**: For dependent commands that must run in order; explicit syntactic distinction from parallel
- **Foreground vs. background agents**: Foreground when results needed immediately; background when work is genuinely independent
- **Worktree isolation**: Required for /batch workers to prevent shared-state conflicts; optional for other parallel agents

## Cross-References

### Relies On Assumptions
- Work independence is reliably assessable before launching parallel units
- Git worktrees provide sufficient isolation for parallel workers
- Completion notifications are reliable and timely — no need for polling
- Parallel Explore agents produce complementary coverage, not redundant duplication

### Protected By Interceptions
- "Don't race" (fork guidelines): never fabricate or predict parallel results before notification arrives
- No-poll rule prevents substituting polling for notification
- /batch research phase must establish independence before workers spawn — plan approval is the gate

### Composes With Patterns
- Model tiering (parallel Haiku Explore agents amplify cost savings)
- /batch coordinator-worker pattern (parallelization is the core economic mechanism of /batch)
- Simplify skill (3-agent parallel review is the simplest application of the pattern)
- Fork cache sharing (cost optimization within parallelization)

### Instances Across Frameworks
- **BMAD**: Party mode spawns all agents "in parallel — put all Agent tool calls in a single response so they run concurrently" — same pattern at Scale 3
- Claude Code extends this to Scale 1 (bash tool calls), Scale 2 (forks with cache sharing), and Scale 4 (/batch with worktree isolation) — broader application than BMAD

## Economic Attributes
- **Cost Tier**: variable (Scale 1 is zero-overhead; Scale 4 is high-overhead for setup/coordination but amortized across many workers)
- **When to Skip**: Only skip parallelization when units are dependent on each other's outputs. Sequential bash (`&&`) is the correct pattern for dependent operations. Foreground agents are correct when research results gate the next step.
- **Tradeoff**: Gained: wall-clock time reduction proportional to parallelization degree; allows 30x throughput multiplication for /batch-scale work. Sacrificed: coordination overhead (writing full self-contained prompts for each worker; managing status table; worktree setup); dependency assessment investment up front (research phase for /batch). The framework's claim: for work that is genuinely independent, the coordination overhead is a one-time fixed cost while the latency savings scale linearly with unit count.
