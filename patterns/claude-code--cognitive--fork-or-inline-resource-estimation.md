# Pattern: Fork-or-Inline Resource Estimation

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: resource-estimation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-fork-usage-guidelines.md
- **Lines**: 9-14
- **Quote**:
> Fork yourself (omit `subagent_type`) when the intermediate tool output isn't worth keeping in your context. The criterion is qualitative — "will I need this output again" — not task size.
> - **Research**: fork open-ended questions. If research can be broken into independent questions, launch parallel forks in one message. A fork beats a fresh subagent for this — it inherits context and shares your cache.
> - **Implementation**: prefer to fork implementation work that requires more than a couple of edits. Do research before jumping to implementation.
>
> Forks are cheap because they share your prompt cache. Don't set `model` on a fork — a different model can't reuse the parent's cache.

### Additional Occurrences

**Parallel tool calls mandate** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 30-31):
> Launch up to N Explore agents IN PARALLEL (single message, multiple tool calls)

**Output efficiency** (system-prompts/system-prompt-output-efficiency.md, lines 6-7):
> Go straight to the point. Try the simplest approach first without going in circles. Do not overdo it. Be extra concise.

**Batch worker count scaling** (system-prompts/agent-prompt-batch-slash-command.md, lines 33-34):
> Scale the count to the actual work: few files → closer to 5; hundreds of files → closer to 30. Prefer per-directory or per-module slicing over arbitrary file lists.

## Pattern Description

Claude Code provides an explicit decision framework for when to fork vs. proceed inline. The primary criterion is context value: "will I need this output again?" If intermediate tool outputs would pollute the parent's context window without being needed for future reasoning, fork the work. If the outputs need to stay in-context for sequential reasoning, do the work inline.

A secondary consideration is cache efficiency: forks share the parent's prompt cache, making them cheaper than fresh subagents. Setting a different model on a fork breaks cache sharing and is therefore prohibited.

The parallel-vs-sequential decision is similarly explicit: when tool calls are independent (their outputs don't depend on each other), launch them in a single message to run in parallel. When they're sequential (each depends on the previous), chain them. The framework identifies missed concurrency as an efficiency anti-pattern in the Simplify skill.

## Underlying Theory

Context window is a limited resource. Every tool output that lands in the parent's context reduces the space available for reasoning. Research outputs (file contents, grep results, git logs) are often consumed once and not needed again. Putting them inline expands context without benefit. Forking moves them out of the parent's context window while making the research available via the fork's final response.

The framework's emphasis on parallel execution reflects a theory about LLM latency: sequential tool calls are the default path (each call completes before the next begins), but in many cases the calls are genuinely independent and parallelism is free. Failing to parallelize is "unnecessary work" — one of the ten primary failure modes in the framework report.

## Mechanism

### Structure
Fork decision tree:
1. Will I need this intermediate output for further reasoning? → inline
2. Is this output polluting my context window? → fork
3. Is this research that can be broken into independent questions? → parallel forks
4. Is this implementation work? → fork if > couple of edits

Parallel tool call decision:
1. Are these tool calls independent (outputs don't depend on each other)? → parallel (single message)
2. Do they depend on each other? → sequential

Fork model rule:
- Never set `model` on a fork (breaks cache sharing)
- Always pass a short `name` for team panel visibility

### Enforcement
- "The criterion is qualitative — 'will I need this output again'" — explicit decision rule
- "Forks are cheap because they share your prompt cache" — explains the economics
- "Don't set `model` on a fork" — explicit prohibition with reason
- Simplify skill flags "missed concurrency" as an efficiency finding requiring a fix
- Batch command scales worker count to actual work size

### Variations
- **Fork (context-inheriting)**: for research or implementation; inherits parent context; prompt is a directive
- **Fresh subagent (with subagent_type)**: for independent review where context isolation is desired; needs full briefing
- **Parallel forks**: for independent research questions; launched in single message

## Cross-References

### Relies On Assumptions
- Context window pollution has a real cost that can be avoided by forking
- Prompt cache sharing makes forks cheaper than fresh subagents
- Parallel execution is reliably faster when tool calls are independent
- Coordinators can reliably identify which tool calls are independent

### Protected By Interceptions
- "Don't peek" rule prevents context pollution from fork transcripts (reading fork output mid-flight)
- Model prohibition prevents cache-breaking forks
- Simplify skill flags missed concurrency as a required fix

### Composes With Patterns
- fan-out/fan-in (fork/join is the architectural implementation of fan-out/fan-in)
- context-hygiene (forking keeps irrelevant tool outputs out of parent context)
- never-delegate-understanding (fork prompts must still be specific directives)

### Instances Across Frameworks
- **Get-Shit-Done**: fan-out-fan-in-research uses parallel agent spawning but does not provide an explicit "will I need this output again" decision criterion
- Claude Code's qualitative criterion and cache-economics reasoning are unique among analyzed frameworks
