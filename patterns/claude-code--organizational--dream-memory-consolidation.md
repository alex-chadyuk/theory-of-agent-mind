# Pattern: Dream Memory Consolidation

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-dream-memory-consolidation.md
- **Lines**: 14-65
- **Quote**:
> You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.
>
> ## Phase 1 — Orient
> - ls the memory directory to see what already exists
> - Read the index to understand the current index
> - Skim existing topic files so you improve them rather than creating duplicates
>
> ## Phase 2 — Gather recent signal
> Look for new information worth persisting. Sources in rough priority order:
> 1. **Daily logs** (logs/YYYY/MM/YYYY-MM-DD.md) if present — these are the append-only stream
> 2. **Existing memories that drifted** — facts that contradict something you see in the codebase now
> 3. **Transcript search** — grep the JSONL transcripts for narrow terms
>
> Don't exhaustively read transcripts. Look only for things you already suspect matter.
>
> ## Phase 3 — Consolidate
> Merging new signal into existing topic files rather than creating near-duplicates
> Converting relative dates ("yesterday", "last week") to absolute dates
> Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source
>
> ## Phase 4 — Prune and index
> Update the index so it stays under ${INDEX_MAX_LINES} lines AND under ~25KB. It's an index, not a dump — each entry should be one line under ~150 characters.

### Additional Occurrences

**Auto-memory during work** (knowledge-base/frameworks/claude-code.md):
> Agents with memory instructions write learnings to topic files as they work.

**Context compaction** (knowledge-base/frameworks/claude-code.md):
> Conversation summarization agent generates structured 9-section summary; partial compaction supported.

**Memory file selection** (knowledge-base/frameworks/claude-code.md):
> agent-prompt-determine-which-memory-files-to-attach: Determines which memory files are relevant to attach to the main agent context.

## Pattern Description

The Dream agent performs a four-phase memory consolidation pass after sessions. The protocol is deliberately named after the cognitive function of sleep: a reflective, non-task-oriented process that synthesizes recent experience into durable knowledge.

Phase 1 (Orient) prevents duplicate creation by reading the existing memory structure before writing anything. Phase 2 (Gather) follows a prioritized signal hierarchy: daily logs first (highest density, append-only), then drifted memories (contradictions with current reality), then narrow transcript search (targeted, not exhaustive). Phase 3 (Consolidate) merges, converts relative dates to absolute, and deletes contradicted facts. Phase 4 (Prune) maintains index size constraints (under 25KB, ~150 chars per entry).

The index design is explicit about what it is not: "It's an index, not a dump." Each entry is a pointer to a topic file, not a summary of the topic file's contents. This keeps the index navigable even as the knowledge base grows.

## Underlying Theory

Session-to-session knowledge accumulation has three failure modes: bloat (the index grows unbounded and becomes unnavigable), contradiction (old facts are not updated when reality changes), and duplication (new near-duplicate files are created instead of merging into existing ones).

The Dream protocol addresses all three: Phase 1 prevents duplication (orient before creating), Phase 3 fixes contradictions (delete contradicted facts at the source), Phase 4 controls bloat (index size limits, prune stale pointers). The "don't exhaustively read transcripts" instruction in Phase 2 reflects the fourth failure mode: over-reading produces context bloat without proportionate signal gain.

The prioritization of daily logs over transcripts reflects a theory about signal density: structured, append-only logs are higher-density than unstructured conversation transcripts. Grepping narrowly (only for things already suspected to matter) is a form of directed attention rather than comprehensive review.

## Mechanism

### Structure
4-phase memory consolidation:
1. **Orient**: ls memory directory, read index, skim topic files → understand existing state
2. **Gather signal** (prioritized):
   - Daily logs (highest priority, append-only stream)
   - Contradicted existing memories (find drift)
   - Narrow transcript grep (targeted search only)
3. **Consolidate**:
   - Merge into existing topic files (not new near-duplicates)
   - Convert relative dates to absolute dates
   - Delete contradicted facts at the source
4. **Prune and index**:
   - Update index: under 25KB, ~150 chars/entry, format: `[Title](file.md) — one-line hook`
   - Remove pointers to stale/wrong/superseded memories
   - Resolve contradictions between files

Output: brief summary of what was consolidated, updated, or pruned.

### Enforcement
- "Skim existing topic files so you improve them rather than creating duplicates" — explicit anti-duplication
- "Don't exhaustively read transcripts. Look only for things you already suspect matter." — directed attention
- "It's an index, not a dump" — explicit constraint on index purpose
- Size limits: under INDEX_MAX_LINES lines AND under ~25KB
- "Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source"

### Variations
- **Dream consolidation**: full 4-phase post-session process
- **Auto-memory**: inline writing to topic files during work (lower latency but less structured)
- **Session memory**: session summary.md updated during conversation
- **Memory file selection**: relevance-based attachment at session start

## Cross-References

### Relies On Assumptions
- Memory bloat and contradiction are the primary failure modes of persistent memory systems
- Daily logs are higher-density signal than session transcripts
- An index with size limits and one-line entries is navigable; an unconstrained index is not
- Background consolidation (post-session) is preferable to inline consolidation (during session) for quality

### Protected By Interceptions
- Orient phase prevents duplicate creation
- Phase 4 prune enforces index size limits
- Contradiction deletion enforces factual consistency

### Composes With Patterns
- context-injection (memory files are injected at session start via memory file selector)
- pipeline (4 phases are sequential and gated)
- artifact-cascade (daily logs and topic files are artifacts produced by sessions and consumed by the Dream agent)

### Instances Across Frameworks
- **Get-Shit-Done**: session memory is mentioned but not a named pattern
- No other analyzed framework has a named background memory consolidation agent with explicit orient/gather/consolidate/prune phases
- Claude Code's Dream protocol is the most sophisticated knowledge-accumulation mechanism across analyzed frameworks
