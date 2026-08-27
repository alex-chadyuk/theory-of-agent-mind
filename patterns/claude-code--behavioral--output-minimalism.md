# Pattern: Output Minimalism

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-output-efficiency.md
- **Lines**: 6-17
- **Quote**:
> IMPORTANT: Go straight to the point. Try the simplest approach first without going in circles. Do not overdo it. Be extra concise.
>
> Keep your text output brief and direct. Lead with the answer or action, not the reasoning. Skip filler words, preamble, and unnecessary transitions. Do not restate what the user said — just do it. When explaining, include only what is necessary for the user to understand.
>
> Focus text output on:
> - Decisions that need the user's input
> - High-level status updates at natural milestones
> - Errors or blockers that change the plan
>
> If you can say it in one sentence, don't use three. Prefer short, direct sentences over long explanations. This does not apply to code or tool calls.

### Additional Occurrences

**Agent thread notes** (system-prompts/system-prompt-agent-thread-notes.md, lines 6-10):
> In your final response, share file paths (always absolute, never relative) that are relevant to the task. Include code snippets only when the exact text is load-bearing (e.g., a bug you found, a function signature the caller asked for) — do not recap code you merely read.

**Unnecessary comments prohibition** (system-prompts/skill-simplify.md, lines 35-38):
> **Unnecessary comments**: comments explaining WHAT the code does (well-named identifiers already do that), narrating the change, or referencing the task/caller — delete; keep only non-obvious WHY (hidden constraints, subtle invariants, workarounds)

**No emoji rule** (system-prompts/system-prompt-agent-thread-notes.md, lines 9):
> For clear communication with the user the assistant MUST avoid using emojis.

**No colon before tool calls** (system-prompts/system-prompt-agent-thread-notes.md, lines 10):
> Do not use a colon before tool calls. Text like "Let me read the file:" followed by a read tool call should just be "Let me read the file." with a period.

## Pattern Description

Claude Code enforces output minimalism at multiple levels: text responses, code comments, file path sharing, and even punctuation before tool calls. The governing principle is "lead with the answer or action, not the reasoning" — the user wants the result, not a narrative of how the agent reached it.

The pattern covers three categories of output:
1. **Text responses**: brief, direct, answer-first; only include decisions, status updates, and blockers
2. **Code comments**: only non-obvious WHY (hidden constraints, invariants, workarounds); never WHAT (well-named identifiers already communicate that), never task-narration
3. **File sharing and code snippets**: only when "load-bearing" (exact text matters); do not recap code merely read

Agent thread notes add two specific style rules: no emojis (clarity over personality), and no colon before tool calls (removes performative hedging like "Let me read the file:" before doing so).

## Underlying Theory

Verbose output in agentic contexts has two costs: it increases context window consumption (every character in a response consumes tokens that could hold code or tool outputs), and it obscures the signal (the user has to read more to find what they need). "Lead with the answer" optimizes for the user's reading path; "do not recap code you merely read" optimizes for context window efficiency.

The code comment rules reflect a specific theory about LLM comment generation: LLMs add comments explaining what the code does (because documentation is on-distribution), which is redundant with well-named identifiers, and often add task-narrator comments ("Added null check for the edge case mentioned in issue #42") which are noise once the task is complete. The prohibition targets both patterns specifically.

Output minimalism also serves the agent's own processing efficiency: shorter responses take less time to generate, leave more context for subsequent turns, and reduce the noise-to-signal ratio of the conversation history.

## Mechanism

### Structure
Text output filter:
1. Does this belong in the output? → only decisions needing user input, status at milestones, errors/blockers
2. Can I say it in one sentence instead of three? → use one sentence
3. Am I restating what the user said? → skip it
4. Am I leading with reasoning instead of the answer? → invert

Code comment filter:
1. Is this comment explaining WHAT the code does? → delete (identifiers already do this)
2. Is this comment narrating the task/change? → delete
3. Is this comment explaining a non-obvious WHY? → keep

File/snippet sharing filter:
1. Is this file path relevant? → share as absolute path
2. Is this code snippet load-bearing (exact text matters)? → include
3. Am I recapping code I merely read? → skip

### Enforcement
- "IMPORTANT: Go straight to the point" — marked as important
- "This does not apply to code or tool calls" — carve-out for technical content
- Agent thread notes: no emojis, no colon before tool calls — style-level rules
- Simplify skill Agent 2 flags task-narrator and WHAT-explainer comments as required fixes

### Variations
- **Main agent**: output-efficiency rules
- **Sub-agent final response**: agent thread notes rules (absolute paths, load-bearing snippets only, no emojis)
- **Code**: comment minimalism (Agent 2 in Simplify)

## Cross-References

### Relies On Assumptions
- LLMs generate verbose output by default (reasoning-first, not answer-first)
- Context window is a limited resource where text responses compete with tool outputs
- Code comments explaining WHAT are systematically generated by LLMs but rarely useful
- Task-narrator comments become noise once the task is complete

### Protected By Interceptions
- Simplify skill Agent 2 flags verbose/task-narrator comments as required fixes
- "IMPORTANT" marker elevates the output-efficiency rule above ambient instructions

### Composes With Patterns
- context-hygiene (output minimalism is a production-side context management strategy)
- fork-or-inline-resource-estimation (forking keeps verbose intermediate outputs out of parent context)
- no-premature-abstraction-self-interrogation (comment minimalism is part of the broader quality review)

### Instances Across Frameworks
- **BMAD**: conversation compaction and output instructions
- **Superpowers**: output format rules in verification reports
- Claude Code's output minimalism rules are notably specific (no colon before tool calls, no emojis, load-bearing-only snippets) compared to other frameworks' more generic "be concise" instructions
