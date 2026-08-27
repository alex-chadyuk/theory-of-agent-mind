# Assumption: Each Command Fits Within a Single Agent Context Window

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/clarify.md
- **Lines**: 91-100
- **Quote**:
> 3. Generate (internally) a prioritized queue of candidate clarification questions (maximum 5). Do NOT output them all at once. Apply these constraints:
>     - Maximum of 5 total questions across the whole session.
>     - Each question must be answerable with EITHER:
>        - A short multiple-choice selection (2-5 distinct, mutually exclusive options), OR
>        - A one-word / short-phrase answer (explicitly constrain: "Answer in <=5 words").

### Supporting Evidence
- **File**: templates/commands/specify.md, lines 107-109 — "**LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total** / Prioritize clarifications by impact: scope > security/privacy > user experience > technical details" — bounding the number of clarifications implicitly limits context consumption.
- **File**: templates/commands/plan.md, lines 108-130 — Phase 0 and Phase 1 expect the agent to read spec, constitution, generate research.md, data-model.md, contracts/, and quickstart.md all within a single command invocation.
- **File**: templates/commands/implement.md, lines 86-170 — The implement command expects the agent to read tasks.md, plan.md, data-model.md, contracts/, research.md, quickstart.md, AND then execute all implementation phases — all within one session.
- Absence: No command mentions context window limits, context budget management, checkpointing, or strategies for resuming work across multiple sessions.

## The Assumption

Spec Kit assumes that every command — including the most demanding ones like implement (which reads multiple design documents and executes all implementation tasks) — will fit comfortably within a single agent context window. There is no context window management, no chunking strategy, no checkpointing mechanism, and no guidance for what to do when context runs out mid-command. The framework contains no concept of "context budget" that appears in frameworks like Get-Shit-Done.

## Why This Is an Assumption

Context windows vary dramatically across models and agents — from 8K tokens (older models) to 200K+ tokens (Claude, Gemini). A complex feature specification with multiple user stories, combined with the command template text itself, the constitution, research documents, and the generated output, could easily exceed smaller context windows. The implement command is particularly risky: it must hold the entire implementation plan, task list, and progressively generate code for all tasks. A framework making a different assumption would include context monitoring, automatic checkpointing, or multi-session continuation strategies.

## Implications

This assumption means users on agents with smaller context windows may experience silent quality degradation during long commands — especially implement, which has no natural stopping points besides phase boundaries. The framework's quality could vary significantly based purely on the underlying model's context window size, with no framework-level mitigation. The bounding constraints (max 3 clarifications in specify, max 5 questions in clarify) can be understood as indirect context management, but they are framed as UX choices rather than context budget strategies.

## Dependencies and Conflicts

### Depends On
- Agent context windows are large enough for the most complex command execution
- Quality does not degrade within a single long command execution
- Agent platforms handle context overflow gracefully

### Conflicts With
- get-shit-done's explicit context degradation curve model (0-30% PEAK, 30-50% GOOD, 50-70% DEGRADING, 70%+ POOR)
- get-shit-done's 2-3 task per plan limit designed to keep context usage below ~50%
- superpowers' context pollution awareness and fresh-context subagent dispatch

### Related Patterns
- Bounded questioning pattern (max 3 clarifications, max 5 questions) as indirect context management
- Natural context reset at command boundaries

### Related Interceptions
- None. No context monitoring or management interceptions exist.
