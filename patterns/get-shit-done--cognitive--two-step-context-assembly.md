# Pattern: Two-Step Context Assembly

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 1072-1119
- **Quote**:
> Two-step context assembly: digest for selection, full read for understanding.
>
> Step 1 — Generate digest index:
> node "$HOME/.claude/get-shit-done/bin/gsd-tools.cjs" history-digest
>
> Step 2 — Select relevant phases (typically 2-4):
> Score each phase by relevance to current work:
> - affects overlap: Does it touch same subsystems?
> - provides dependency: Does current phase need what it created?
> - patterns: Are its patterns applicable?
> - Roadmap: Marked as explicit dependency?
> Select top 2-4 phases. Skip phases with no relevance signal.
>
> Step 3 — Read full SUMMARYs for selected phases
> Step 4 — Keep digest-level context for unselected phases

### Additional Occurrences
- agents/gsd-planner.md, lines 1095-1099: Extraction from full SUMMARYs — "How things were implemented (file patterns, code structure), Why decisions were made (context, tradeoffs), What problems were solved (avoid repeating), Actual artifacts created."
- agents/gsd-planner.md, lines 1101-1107: Digest-level retention — "For phases not selected, retain from digest: tech_stack, decisions, patterns."

## Pattern Description

When loading project history, the planner uses a two-step process to manage context consumption. First, it generates a lightweight digest of all prior phases (compact summaries). Then, it scores each phase by relevance to the current work and selects 2-4 phases for full SUMMARY reads. Unselected phases retain only digest-level context (tech stack, decisions, patterns). This avoids loading all history into context while ensuring the most relevant prior work is fully understood.

## Underlying Theory

Multi-phase projects accumulate extensive history. Loading all prior phase SUMMARYs would consume significant context budget before planning even begins, triggering the quality degradation curve. But ignoring history leads to repeated mistakes, inconsistent patterns, and missed dependencies. The two-step approach optimizes the information-to-context ratio: cheap digests for breadth, expensive full reads for depth on the most relevant phases.

## Mechanism

### Structure
1. Generate digest index via `history-digest` tool (compact per-phase summaries)
2. Score each phase by 4 relevance criteria (affects overlap, provides dependency, patterns, roadmap dependency)
3. Select top 2-4 phases by score
4. Read full SUMMARYs for selected phases — extract implementation patterns, decisions, problems, artifacts
5. Retain digest-level context for unselected phases — tech_stack, decisions, patterns only
6. Also read STATE.md (decisions, todos) and RETROSPECTIVE.md (patterns to follow/avoid)

### Enforcement
Prompt text with specific tool commands. The `history-digest` tool provides the infrastructure for Step 1. The 4-criterion scoring framework guides selection.

### Variations
- Early phases (1-2 prior): Read all SUMMARYs directly (no selection needed)
- Mid-project (3-6 prior): Full two-step process with 2-4 selected
- Late project (7+ prior): Digest becomes essential; only most relevant phases get full reads

## Cross-References

### Relies On Assumptions
- Context rot degrades output quality (motivates selective reading)
- File-based state suffices (SUMMARYs and digests are the persistence mechanism)
- Plans are sufficient prompts (selected context must be sufficient for planning)

### Protected By Interceptions
- Context depletion warning (runtime check that context assembly didn't consume too much)
- Analysis paralysis guard (prevents over-reading during context assembly)

### Composes With Patterns
- Context budget estimation (context assembly costs must fit within the planning budget)
- Quality degradation awareness (the curve model drives the selective approach)
- Mandatory initial read (executors do a simpler version — read files listed in the plan)

### Instances Across Frameworks
- No other analyzed framework implements a two-step context assembly strategy. Superpowers uses fresh context per subagent but doesn't address how to selectively load project history.
