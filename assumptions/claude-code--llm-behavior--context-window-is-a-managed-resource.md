# Assumption: Context Window Degradation Is a First-Class Performance Risk Requiring Active Management

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- From framework report on context compaction:
> Full compaction: 9-section structured summary preserves technical details, file paths, code snippets, user feedback, pending tasks

### Supporting Evidence
- **File**: system-prompts/agent-prompt-dream-memory-consolidation.md, Lines 15
> You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.

- **File**: system-prompts/system-prompt-fork-usage-guidelines.md, Lines 10-14
> Fork yourself (omit `subagent_type`) when the intermediate tool output isn't worth keeping in your context. The criterion is qualitative — "will I need this output again" — not task size.
> Forks are cheap because they share your prompt cache. Don't set `model` on a fork — a different model can't reuse the parent's cache.

- From framework report on sub-agent context:
> Context-inheriting forks (no subagent_type) share parent's prompt cache
> Fresh agents (with subagent_type) require full briefing in the prompt
> Fork output files not read mid-flight — only completion notification consumed

- From framework report describing system-reminder-token-usage:
> token-usage... system reminders dynamically injected as events occur

## The Assumption

Claude Code treats the context window as a scarce, performance-critical resource that degrades quality when full and requires active management through multiple mechanisms: forking to avoid accumulating intermediate tool output, compaction to replace exhausted conversation history with structured summaries, cross-session memory files to externalize persistent knowledge, and the Dream consolidation agent to maintain the quality of that external memory. The assumption is that context quality (what's in the context) affects output quality significantly enough to justify this management overhead.

## Why This Is an Assumption

Some frameworks treat the context window as simply "the current conversation" and accept degraded performance near the limit as an unavoidable consequence. Claude Code's multi-layer context management strategy assumes that (a) context quality can be engineered — a carefully compacted context can preserve the right signal while discarding noise — and (b) the engineering cost (compaction agent, dream consolidation, fork overhead) is worth the quality improvement. The "will I need this output again" criterion for forking is a direct expression of this assumption: it treats keeping output in context as a cost that must be justified.

## Implications

The context management architecture makes Claude Code significantly more complex than frameworks that ignore this concern. The compaction agent has a 9-section structured format specifically designed to preserve the information needed to continue work without context loss. The fork preference for research (not for implementation) reflects the assumption that research output is low-reuse (doesn't need to stay in context) while implementation details are high-reuse. The cross-session memory system extends context management beyond the session boundary.

## Dependencies and Conflicts

### Depends On
- The compaction agent's 9-section summary format captures the right information to resume work
- Fork-then-discard is efficient enough that the overhead is worth the context space saved
- Cross-session memory files are maintained accurately enough to orient future sessions

### Conflicts With
- Simple use cases where context management overhead is unnecessary
- Minimal mode, which disables auto-memory, potentially leaving context management entirely to the user

### Related Patterns
- Fork/join for research to avoid context accumulation
- 9-section compaction summary format
- Dream consolidation for cross-session persistence

### Related Interceptions
- Token usage system reminder (informs agent of context pressure)
- Memory file selector agent (determines which files to attach to avoid unnecessary context load)

### Theory Linkage
- Context as working memory: the framework applies principles of working memory management (externalize what you don't need, compress what you must keep, index what you'll need later) to the LLM context window
