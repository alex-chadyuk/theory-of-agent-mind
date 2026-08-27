# Assumption: Orchestration Happens via Direct MCP Tool Calls, Not Sub-Agent Spawns

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 177-187, 196-201
- **Quote**:
> **For MCP**:
> ```
> mcp__task-master-ai__parse_prd: input=".taskmaster/docs/prd.md", numTasks=<recommended>, research=true
> mcp__task-master-ai__expand_all: research=true
> ```
> ...
> - MCP: `mcp__task-master-ai__add_task` with title, description, details=template, dependencies, priority=high

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 691-704 — `cmd_init_taskmaster --method mcp` returns `params` for `mcp__task-master-ai__initialize_project` rather than calling it directly: "MCP initialization must be done via AI tool call".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 178-248 — references sub-agents (`blind-validator`, `Explore`, `general-purpose`, `research-squadron`) as Claude Code Task-tool agents — these are the framework's only "sub-agent" references and they are TARGET agents the host invokes, not skill-controlled spawns.
- **File**: prd-taskmaster/SKILL.md, frontmatter — `allowed-tools` does not include `Task` (the Claude Code sub-agent invocation tool); the skill itself cannot spawn sub-agents.

## The Assumption

PRD-Taskmaster's orchestration model is "main agent calls MCP tools (and optionally CLI shells)". The skill itself cannot spawn sub-agents — its `allowed-tools` list (Read/Write/Edit/Grep/Glob/Bash/AskUserQuestion) explicitly excludes the Task tool. Heavy lifting (task generation, expansion) is delegated to a SEPARATE service (Taskmaster) reached via tool calls; advisory specialization (blind validation, exploration) is delegated to host-provided sub-agents the SKILL.md itself never invokes — they are referenced only in the host CLAUDE.md.

## Why This Is an Assumption

A different orchestration architecture would let the skill spawn sub-agents directly: a planner, a writer, a validator, a researcher. PRD-Taskmaster does not do this — it relies on (a) MCP tools as the heavy-lift integration point, and (b) the host's CLAUDE.md to instruct the host agent to use sub-agents during downstream task execution. The skill itself is a single-agent monolithic skill. This is a clean separation but loses the per-task specialization that frameworks like BMAD (with its persona system) leverage.

## Implications

- The skill cannot run the validator and writer in parallel sub-contexts; everything happens in the main agent's turn.
- Sub-agent expertise (blind-validator) is requested but not bundled — see `prd-taskmaster--agent-capability--external-subagents-exist-in-host.md`.
- The Taskmaster MCP/CLI is treated as a black-box service, not as a sub-agent — the framework calls it like a function, not like a colleague.
- Without `Task` in allowed-tools, the skill explicitly cannot fan out to research/explore/review at PRD-construction time. All discovery happens in the main agent's context.
- The framework's parallelism (3-5 concurrent tasks in execution modes) is HOST-orchestrated, not skill-orchestrated — the SKILL describes the rules, the host agent (which may have Task tool access in its broader allowed-tools) actually runs the parallelism.

## Dependencies and Conflicts

### Depends On
- The host platform exposes `mcp__task-master-ai__*` tool calls (Claude Code with the right MCP server installed).
- The host platform separately provides sub-agents the CLAUDE.md template references.
- The main agent's context is large enough to absorb all PRD-construction work in one conversation.

### Conflicts With
- Multi-agent frameworks (BMAD's persona system, Spec Kit's role-based agents).
- Frameworks that fan out research / validation in parallel sub-contexts.
- Frameworks designed for low-context-window models that need delegation to keep main context bounded.

### Related Patterns
- Wrapper-over-Taskmaster architecture as `organizational/pipeline` with external service calls.
- AI-judgment / script-mechanics separation — the script handles mechanics, the main agent handles all judgment.
- Host CLAUDE.md as bridge to sub-agent usage at execution time.

### Related Interceptions
- None — orchestration is implicit in the architecture, not enforced by interceptions.

### Theory Linkage
- **externalization-theory** (mixed): cognition is partly externalized to script.py (deterministic) and partly to MCP-Taskmaster (task expansion), but the LLM's reasoning happens in one main-agent context.
- **autonomy-theory** (graduated-autonomy): the main agent owns the entire workflow; sub-agents enter the picture only AFTER PRD-Taskmaster hands off to execution.
