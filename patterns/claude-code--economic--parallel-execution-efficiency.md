# Pattern: Parallel Execution Efficiency

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-simplify.md (Agent 3: Efficiency Review)
- **Lines**: 41-50
- **Quote**:
> ### Agent 3: Efficiency Review
>
> Review the same changes for efficiency:
>
> 1. **Unnecessary work**: redundant computations, repeated file reads, duplicate network/API calls, N+1 patterns
> 2. **Missed concurrency**: independent operations run sequentially when they could run in parallel
> 3. **Hot-path bloat**: new blocking work added to startup or per-request/per-render hot paths
> 4. **Recurring no-op updates**: state/store updates inside polling loops that fire unconditionally
> 5. **Unnecessary existence checks**: pre-checking file/resource existence before operating (TOCTOU anti-pattern)
> 6. **Memory**: unbounded data structures, missing cleanup, event listener leaks
> 7. **Overly broad operations**: reading entire files when only a portion is needed, loading all items when filtering for one

### Additional Occurrences

**Tool call parallelism mandate** (system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md, lines 27):
> You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance.

**Avoid unnecessary sleep** (knowledge-base/frameworks/claude-code.md):
> Unnecessary work: redundant sleep commands, polling background tasks, running sequential tool calls that could be parallel.

**Batch agent count scaling** (system-prompts/agent-prompt-batch-slash-command.md, lines 33-34):
> Scale the count to the actual work: few files → closer to 5; hundreds of files → closer to 30.

**Plan mode parallel agent launch** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 30):
> Launch up to N Explore agents IN PARALLEL (single message, multiple tool calls)

## Pattern Description

Claude Code applies effort-allocation optimization at three levels: the agent's own behavior (parallel tool calls, no redundant sleep), the code it produces (no N+1 patterns, no unnecessary work), and the multi-agent architecture (parallel fan-out, scaled worker counts). The Simplify skill's Efficiency Review agent (Agent 3) is a dedicated post-implementation audit for efficiency anti-patterns, making efficiency optimization a mandatory phase rather than an aspiration.

The taxonomy of efficiency failures reflects knowledge about where LLMs generate inefficient code: N+1 patterns (looping with database calls), sequential operations that could be parallel (compiling before linking when they're independent), unnecessary existence checks (TOCTOU), hot-path additions that aren't needed on every request, and overly broad reads (fetching all items to filter for one).

The same principles apply to the agent's own tool calls: running `git status`, `git diff`, and `git log` in a single message rather than sequentially, launching all parallel agents in a single message, not sleeping when polling isn't needed.

## Underlying Theory

LLMs generate code in execution order — a loop that calls a database inside each iteration is a natural serialization of "for each item, get data." The N+1 pattern is on-distribution for code generation because it correctly implements the logic; it just does so inefficiently. The efficiency anti-pattern taxonomy encodes the gap between "correct" and "efficient" generation.

For agent tool calls, sequential execution is similarly the default path: each tool call completes before the next is issued. Parallelism requires explicit modeling of tool call independence — "will I need this result before issuing the next call?" The parallel tool call mandate forces this modeling step.

The framework's treatment of missed parallelism as an efficiency finding requiring a fix (not just a recommendation) reflects an economic judgment: parallel execution is reliably faster, and in an agent context where latency affects user experience, wasted sequential time is a real cost.

## Mechanism

### Structure
Post-implementation efficiency audit (Agent 3 in Simplify):
1. Receives full diff
2. Checks for N+1 patterns, sequential operations, hot-path bloat, no-op updates, TOCTOU, memory leaks, overly broad reads
3. Reports findings
4. Coordinator fixes each finding

Agent tool call efficiency (during execution):
1. Before each tool call batch: identify independent tool calls
2. Launch all independent calls in a single message (parallel)
3. Sequential only when outputs depend on each other
4. Avoid sleep unless waiting for an external process that genuinely needs time

Multi-agent architecture efficiency:
1. Determine minimum number of agents needed (not maximum)
2. Scale worker count to actual work (5 for few files; 30 for hundreds)
3. All agents launched in single message (parallel start)

### Enforcement
- "Missed concurrency" is item 2 in the efficiency review checklist — requires a fix, not a recommendation
- "Run multiple tool calls in parallel for optimal performance" — explicit mandate with reason
- Simplify Agent 3 is a dedicated efficiency reviewer — efficiency is a required post-implementation phase
- "Avoid unnecessary sleep" listed as a primary failure mode in the framework report
- Worker count scaling: "Scale the count to the actual work" — prevents both over-provisioning and under-provisioning

## Economic Attributes
- **Cost Tier**: low (parallelism is free; finding efficiency failures post-implementation catches them before production)
- **When to Skip**: efficiency review cannot be skipped as a required phase; individual findings can be skipped if false positives
- **Tradeoff**: parallel execution → lower latency, same total work; sequential execution → higher latency with no quality benefit

## Cross-References

### Relies On Assumptions
- LLMs generate sequential code by default even when parallelism would be correct
- N+1 patterns, TOCTOU checks, and hot-path bloat are predictable LLM generation failure modes
- Parallel tool calls are reliable (commands likely to succeed can be batched)
- Latency is a real cost in agentic contexts (not just throughput)

### Protected By Interceptions
- Simplify Agent 3 makes efficiency review mandatory
- "Missed concurrency" findings must be fixed, not recommended
- Framework report identifies "unnecessary work" as a primary failure mode

### Composes With Patterns
- fan-out/fan-in (parallel agent execution is the architectural application of this principle)
- no-premature-abstraction-self-interrogation (Agent 2 and Agent 3 together cover quality + efficiency)
- fork-or-inline-resource-estimation (fork decision is partly driven by efficiency — forks share cache)

### Instances Across Frameworks
- **BMAD**: continuous-execution-between-checkpoints addresses execution efficiency
- No other analyzed framework has a dedicated post-implementation efficiency review agent with a specific taxonomy of LLM-typical efficiency failures
- Claude Code's Simplify Efficiency Review (Agent 3) is unique across analyzed frameworks
