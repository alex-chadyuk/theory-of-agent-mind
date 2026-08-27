# Pattern: Session Context Injection

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/claude-code.md
- **Lines**: 246-264
- **Quote**:
> **Session-level:**
> - CLAUDE.md auto-discovery injects project context at session start
> - SessionStart hooks can inject additional context
> - System reminders are dynamically injected as events occur during the session
> - Memory files are selectively attached based on relevance (agent-prompt-determine-which-memory-files-to-attach)
>
> **Mid-session:**
> - TodoWrite reminder is injected mid-session if task tracking would help (but agent must never mention the reminder)
> - Partial compaction: user can compact a portion of conversation while preserving recent context
> - Full compaction: 9-section structured summary preserves technical details, file paths, code snippets, user feedback, pending tasks
>
> **Cross-session:**
> - Session memory files (summary.md) persist key decisions, errors, and state
> - Topic memory files organized by domain (code patterns, architectural decisions, etc.)
> - Memory index maintained under 25KB / ~150 chars per entry
> - Dream consolidation: background agent periodically synthesizes recent session transcripts

### Additional Occurrences

**Learning mode scaffolding** (system-prompts/system-prompt-learning-mode.md, lines 26-38):
> **TodoList Integration**: If using a TodoList for the overall task, include a specific todo item like "Request human input on [specific decision]" when planning to request human input.

**Sub-agent context management** (knowledge-base/frameworks/claude-code.md):
> Context-inheriting forks (no subagent_type) share parent's prompt cache
> Fresh agents (with subagent_type) require full briefing in the prompt

**Memory file selector** (knowledge-base/frameworks/claude-code.md):
> agent-prompt-determine-which-memory-files-to-attach: Determines which memory files are relevant to attach to the main agent context.

## Pattern Description

Claude Code implements a multi-layer context injection strategy that operates at three temporal scales: session-start (CLAUDE.md, memory files, SessionStart hooks), mid-session (event-triggered system reminders, partial compaction), and cross-session (memory consolidation, Dream agent).

Session-start injection is relevance-filtered: memory files are not injected wholesale — a Memory File Selector agent determines which are relevant to the current session's task. CLAUDE.md is auto-discovered from the project directory tree, making context injection automatic for instrumented projects.

Mid-session injection is event-driven: system reminders are injected as specific events occur (file modified, token usage high, new diagnostics, plan mode active). The effect is that the agent's context evolves throughout the session in response to what's happening, not just what was loaded at startup.

Cross-session context is managed through a three-tier memory system: session summary → topic files → Dream consolidation. The Dream agent periodically synthesizes the session-level artifacts into the topic file tier, which is the main long-term knowledge store.

## Underlying Theory

Context is not static. A session begins with an initial context (project knowledge, memory files) but quickly produces new context (tool outputs, diagnostic results, user instructions). An agent that cannot incorporate new context mid-session degrades as the session accumulates information that doesn't fit in the initial framing.

The event-driven system reminders address this by creating hook points where context is injected in response to specific state changes. A "new diagnostics detected" reminder injects information about new compiler errors. A "token usage near limit" reminder injects resource awareness. These are not scheduled injections — they're responsive to what's actually happening.

The memory system addresses the cross-session version of the same problem: knowledge produced in one session should be available in future sessions. Selective injection (Memory File Selector) prevents context bloat from injecting everything — only relevant memory files are attached.

## Mechanism

### Structure
Session-start injection sequence:
1. CLAUDE.md auto-discovery from project directory tree
2. Memory File Selector agent determines relevant memory files
3. SessionStart hooks fire (additional context injection)
4. Initial system prompt fragments assembled conditionally

Mid-session injection:
- File modified → inject file-modified reminder
- Plan mode activated → inject plan mode supercedes reminder
- Token usage near limit → inject token-usage reminder
- New diagnostics → inject new-diagnostics-detected reminder
- TodoWrite not used + tracking would help → inject todowrite-reminder (invisible)

Cross-session context building:
- Session work → auto-memory writes during session
- Session end → session memory update (summary.md)
- Dream agent → consolidate into topic files
- Next session → Memory File Selector reads topic files → selects relevant ones → injected

### Enforcement
- CLAUDE.md auto-discovery is automatic (not opt-in)
- 37 system reminders cover the event space with specific triggers
- Memory File Selector makes selection intelligent rather than wholesale
- Dream consolidation maintains memory quality (no bloat, no contradictions)

### Variations
- **Minimal mode**: CLAUDE.md auto-discovery and auto-memory disabled; context via explicit CLI flags only
- **Sub-agent context**: context-inheriting forks share parent cache; fresh agents need full briefing
- **Learning mode**: TodoList integration for pedagogical context injection

## Cross-References

### Relies On Assumptions
- Static session-start context is insufficient for complex multi-hour sessions
- Event-driven injection is more efficient than polling (inject only when relevant state changes)
- Memory files are relevant selectively; wholesale injection would exceed context budget
- Session-level artifacts (summary.md) are reliable sources for cross-session continuity

### Protected By Interceptions
- Memory File Selector prevents context bloat from over-injection
- Dream consolidation prevents memory file proliferation and contradiction accumulation
- Invisible scaffolding (todowrite-reminder "NEVER mention") prevents injection from becoming obtrusive

### Composes With Patterns
- invisible-scaffolding (event-triggered reminders are the implementation of invisible scaffolding)
- dream-memory-consolidation (Dream is the cross-session tier of context injection)
- modular-system-prompt-pipeline (session context injection is layered on top of the modular prompt assembly)

### Instances Across Frameworks
- **BMAD**: config-driven-context-injection uses configuration files for context
- **Spec-Kit**: extension-hook-injection uses hook points
- Claude Code's three-tier temporal model (session-start, mid-session, cross-session) with a dedicated Memory File Selector agent is the most comprehensive context injection architecture across analyzed frameworks
