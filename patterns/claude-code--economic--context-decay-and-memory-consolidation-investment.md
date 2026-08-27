# Pattern: Context Decay and Memory Consolidation Investment

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-conversation-summarization.md
- **Lines**: 6-36
- **Quote**:
> Your task is to create a detailed summary of the conversation so far, paying close attention to the user's explicit requests and your previous actions. This summary should be thorough in capturing technical details, code patterns, and architectural decisions that would be essential for continuing development work without losing context.

### Additional Occurrences

**Dream consolidation as dedicated background agent** (framework report, knowledge-base/frameworks/claude-code.md):
> Dream Memory Consolidation | Background agent | Triggered post-session | Consolidates session learnings into persistent memory files. 4-phase: orient, gather, consolidate, prune.

**Memory index size limits** (framework report):
> Memory index maintained under 25KB / ~150 chars per entry

**9-section compaction format** (agent-prompt-conversation-summarization.md, lines 24-35):
> 1. Primary Request and Intent
> 2. Key Technical Concepts
> 3. Files and Code Sections
> 4. Errors and fixes
> 5. Problem Solving
> 6. All user messages
> 7. Pending Tasks
> 8. Current Work
> 9. Optional Next Step

**Verbatim quote requirement for next step** (agent-prompt-conversation-summarization.md, lines 34-35):
> If there is a next step, include direct quotes from the most recent conversation showing exactly what task you were working on and where you left off. This should be verbatim to ensure there's no drift in task interpretation.

**Dream agent grep discipline** (framework report):
> "grep narrowly, don't read whole files" instruction is a specific efficiency pattern [in Dream consolidation]

**Memory selector agent** (framework report, component inventory):
> Memory File Selector | Determines which memory files are relevant to attach to the main agent context.

**Context window compaction trigger** (framework report):
> Context Compaction | Automatic/Manual | Near context window limit | Conversation summarization agent generates structured 9-section summary; partial compaction supported.

**Partial compaction** (framework report):
> Partial compaction: user can compact a portion of conversation while preserving recent context

## Pattern Description

The framework invests in three distinct memory preservation mechanisms, each targeting a different decay timescale:

**Short timescale — Context compaction**: When approaching the context window limit, a dedicated summarization agent generates a 9-section structured summary. The format is optimized for resumption: verbatim quotes for next steps (prevents task drift), full file paths and code snippets (prevents lookup cost), all user messages preserved (preserves intent corrections). Partial compaction allows surgical compression of old context while preserving recent context.

**Session timescale — Session memory files**: Agents with memory instructions write `summary.md` during conversations: key decisions, errors encountered, open questions. This persists across context compaction — the session memory survives even after the conversation is compacted.

**Cross-session timescale — Dream consolidation**: A dedicated background agent (4-phase: orient, gather signal, consolidate into topic files, prune) runs post-session to synthesize recent transcripts into durable memory. It actively prunes contradicted or stale facts and maintains a memory index under 25KB (~150 chars per entry). The Dream agent is a whole separate background agent — the framework's clearest signal that memory consolidation is a first-class investment, not an afterthought.

The Memory File Selector is a fourth mechanism: it determines at session start which memory files are relevant to attach — preventing context bloat from loading all memory unconditionally.

## Underlying Theory

The framework's implicit claim: **context decay is a first-class cost driver; the cumulative value of work done in a session exceeds the value of any individual turn, so preserving cross-session context is an investment with large ROI**.

The Dream consolidation agent reveals the most about the framework's model of cognitive economy. Memory consolidation is not just "save notes" — it is a 4-phase protocol with a dedicated agent. The four phases (orient on existing, gather new signal from daily logs and transcripts, consolidate into topic files, prune index) mirror the cognitive operations of human long-term memory formation. The framework treats the cost of forgetting accumulated context (re-learning project conventions, re-discovering past errors, re-understanding architectural decisions) as exceeding the cost of a periodic background consolidation agent.

The 25KB / ~150 char-per-entry memory index limit is an explicit economy of expression constraint: the index must be scannable. Memory that can't be efficiently scanned degrades into noise. The compression discipline of the Dream agent (prune contradicted facts, narrow grep rather than read whole files) reflects a model where memory bloat is itself a cost — too much memory is as bad as too little.

The verbatim-quote requirement for next steps in compaction summaries is a specific anti-drift investment: the cost of generating a verbatim quote is one copy-paste; the cost of task drift from paraphrase is re-establishing intent after resumption.

## Mechanism

### Structure
**Context compaction** (triggered near context window limit):
1. Summarization agent generates 9-section structured summary
2. Sections ordered by resumption priority: intent first, pending tasks last
3. Next-step section includes verbatim quotes to prevent drift
4. Full code snippets and file paths preserved
5. Conversation replaced with summary + recent context window

**Dream consolidation** (triggered post-session, background):
1. Orient: read existing memory index to understand current state
2. Gather signal: daily logs > contradicted memories > transcript grep (narrowly)
3. Consolidate: merge new signal into appropriate topic files
4. Prune: remove contradicted/stale facts, update index under 25KB

**Session memory** (ongoing, agent-driven):
- Write to summary.md at key decisions, errors, open questions
- Persists through context compaction cycles

**Memory selector** (session start):
- Evaluate relevance of each memory file to current task
- Attach only relevant files — prevents unconditional context bloat

### Enforcement
- Dedicated Dream agent (not just instructions to the main agent) enforces consolidation investment
- 25KB index limit with ~150 char/entry enforces compression discipline
- Verbatim quote requirement in compaction enforces anti-drift discipline
- Partial compaction option preserves recent context while compressing old — prevents over-compression

### Variations
- **Full compaction**: entire conversation → 9-section summary (near context limit)
- **Partial compaction**: user-selected portion → summary (surgical compression)
- **Auto memory**: agents with domain-specific memory instructions write topic files during work
- **Dream agent**: post-session background consolidation across multiple sessions

## Cross-References

### Relies On Assumptions
- Session transcripts contain reliable signal for long-term memory — the Dream agent's gather phase assumes this
- A 4-phase consolidation protocol reliably prevents memory bloat while preserving important facts
- Verbatim quotes prevent task drift better than paraphrase
- 25KB is a meaningful upper bound on useful memory index size
- Memory file selection is reliable — the selector agent can distinguish relevant from irrelevant memory

### Protected By Interceptions
- Memory index size limit prevents uncontrolled bloat
- Dream agent's prune phase actively removes contradicted facts (prevents stale facts persisting)
- "grep narrowly, don't read whole files" efficiency constraint prevents the Dream agent from itself consuming excessive context
- Partial compaction protects recent context from over-compression

### Composes With Patterns
- Model tiering (Dream agent is a background agent; Memory selector is a light evaluation task — both could use lighter models)
- Parallelization investment (session memory writes can be done in parallel with task execution)
- Output efficiency (150-char/entry limit mirrors the "one sentence, not three" output principle)

### Instances Across Frameworks
- **BMAD**: Context window pressure management addresses memory compression but does not invest in a dedicated background consolidation agent
- Claude Code is distinctive in the Dream agent: a whole separate agent dedicated to cross-session memory synthesis, treating cognitive economy as infrastructure rather than as an ad-hoc practice

## Economic Attributes
- **Cost Tier**: medium (compaction agent runs at context limit — unavoidable; Dream agent is background — low marginal cost per session; session memory writes are ongoing low-cost; Memory selector adds one evaluation step per session start)
- **When to Skip**: Context compaction is automatic (near context limit); Dream consolidation is background (no user decision required); session memory writes are optional per agent design. Memory selector can be skipped in short sessions where all memory is clearly relevant.
- **Tradeoff**: Gained: cross-session knowledge persistence; resumption without re-learning project context; accumulated project intelligence that improves with use. Sacrificed: per-session background agent cost for Dream consolidation; context overhead of loaded memory files; compaction latency when triggered. The framework's bet: the value of preserved context over multiple sessions substantially exceeds the per-session overhead of maintaining it.
