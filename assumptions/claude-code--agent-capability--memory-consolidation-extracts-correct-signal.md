# Assumption: Session Transcripts Contain the Right Signal for Durable Memory

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-dream-memory-consolidation.md
- **Lines**: 15-19
- **Quote**:
> You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-dream-memory-consolidation.md, Lines 24-38
> Look for new information worth persisting. Sources in rough priority order:
> 1. **Daily logs** (`logs/YYYY/MM/YYYY-MM-DD.md`) if present — these are the append-only stream
> 2. **Existing memories that drifted** — facts that contradict something you see in the codebase now
> 3. **Transcript search** — if you need specific context... grep the JSONL transcripts for narrow terms

- **File**: system-prompts/agent-prompt-dream-memory-consolidation.md, Lines 44-52
> Focus on:
> - Merging new signal into existing topic files rather than creating near-duplicates
> - Converting relative dates ("yesterday", "last week") to absolute dates so they remain interpretable after time passes
> - Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source

- **File**: system-prompts/system-prompt-agent-memory-instructions.md, Lines 8
> If the user mentions "memory", "remember", "learn", "persist", or similar concepts, OR if the agent would benefit from building up knowledge across conversations (e.g., code reviewers learning patterns, architects learning codebase structure, etc.), include domain-specific memory update instructions in the systemPrompt.

## The Assumption

Claude Code's Dream memory consolidation system assumes that (1) session transcripts contain sufficient signal to distinguish important from unimportant learnings, (2) a separate consolidation agent running post-session can correctly identify what to persist, merge, or prune, and (3) the resulting topic files accurately represent the codebase state for future sessions. The assumption also requires that the 4-phase consolidation protocol (orient, gather, consolidate, prune) reliably prevents both memory bloat and memory gaps.

## Why This Is an Assumption

An alternative theory of memory would say that session transcripts are highly noisy — full of exploratory tool calls, false starts, and incidental discoveries that the consolidation agent cannot distinguish from genuine insights. Under this theory, consolidation would produce either over-full memory files (capturing noise as signal) or under-full ones (pruning genuine insights). The framework addresses this partially by instructing the consolidation agent to grep narrowly rather than reading entire transcripts, but this itself assumes the agent knows what to look for.

## Implications

The Dream system means Claude Code's effective knowledge across sessions depends on the quality of consolidation runs. A consolidation that misidentifies signal will degrade the accuracy of future sessions silently — the agent will confidently act on stale or wrong memories without knowing they were wrong. The framework includes a mechanism to delete contradicted facts, but this requires the consolidation agent to notice the contradiction, which requires reading the current codebase state accurately.

## Dependencies and Conflicts

### Depends On
- Session transcripts are reliably formatted JSONL that the consolidation agent can parse
- The 25KB / 150-char-per-entry index constraint prevents bloat while preserving navigability
- Dream runs happen frequently enough to capture recent signal before it becomes stale

### Conflicts With
- The framework's own skepticism about LLM self-reports (Verification Specialist) — the Dream agent's output is itself an LLM self-report about what matters
- The "no runtime behavior data" caveat in the framework report: how consolidation actually performs is not validated

### Related Patterns
- 4-phase dream protocol (orient → gather → consolidate → prune)
- Memory index as navigation layer (not a dump)

### Related Interceptions
- Index size limits (25KB, 150 chars/entry) as bloat prevention mechanism

### Theory Linkage
- Cognitive metaphor: "dream" deliberately invokes the neuroscience hypothesis that sleep consolidates important memories and prunes unimportant ones — the framework is betting this metaphor transfers to LLMs
