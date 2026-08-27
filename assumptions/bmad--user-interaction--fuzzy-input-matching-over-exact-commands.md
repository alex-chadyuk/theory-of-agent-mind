# Assumption: Users Provide Fuzzy Natural Language Input, Not Exact Commands

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 62-64
- **Quote**:
> **STOP and WAIT for user input** — Do NOT execute menu items automatically. Accept number, menu code, or fuzzy command match.
>
> **CRITICAL Handling:** When user responds with a code, line number or skill, invoke the corresponding skill by its exact registered name from the Capabilities table.

### Supporting Evidence
- **File**: src/core-skills/bmad-help/SKILL.md, Lines 55
> **Descriptions carry routing context** — some contain cycle info and alternate paths (e.g., "back to DS if fixes needed"). Read them as navigation hints, not just display text.

- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, Lines 61
> **Fuzzy matching**: Be flexible with document names — users may use variations like `epics.md`, `bmm-epics.md`, `user-stories.md`, etc.

- **File**: src/core-skills/bmad-party-mode/SKILL.md, Lines 125
> When the user says they're done (any natural phrasing — "thanks", "that's all", "end party mode", etc.), give a brief wrap-up... Don't force exit triggers — just read the room.

- **File**: src/core-skills/bmad-advanced-elicitation/SKILL.md, Lines 4
> Use when user asks for deeper critique or mentions a known deeper critique method, e.g. socratic, first principles, pre-mortem, red team.

## The Assumption

BMAD assumes that users interact through natural, fuzzy language rather than precise commands. The framework accepts "number, menu code, or fuzzy command match" for menu selections. It uses "fuzzy matching" for document discovery. Party Mode reads exit intent from natural phrasing ("thanks," "that's all"). Skill activation triggers on approximate descriptions rather than exact commands. At the same time, BMAD converts this fuzzy input into exact internal routing ("invoke the corresponding skill by its exact registered name"), creating a fuzzy-input-to-exact-routing translation layer.

## Why This Is an Assumption

This assumes users prefer natural language interaction over precise command syntax, and that the LLM can reliably translate fuzzy intent into exact skill invocations. The opposite assumption would be a CLI-style interaction model where users type exact commands with exact syntax, removing ambiguity at the cost of naturalness. Some frameworks use strict command parsing to avoid misinterpretation. BMAD's position is that the LLM itself should handle the translation from fuzzy to precise, leveraging its natural language understanding.

## Implications

The framework cannot use traditional command parsing -- it relies on the LLM's judgment to match fuzzy input to registered capabilities. This creates a potential failure mode where the LLM matches input to the wrong capability, which is why the framework simultaneously instructs "DO NOT invent capabilities on the fly." The fuzzy matching extends beyond user input to document discovery ("users may use variations"), creating a flexible-but-fragile discovery system that relies on LLM judgment throughout.

## Dependencies and Conflicts

### Depends On
- LLM can reliably translate fuzzy input to exact skill invocations
- Document naming variations are predictable enough for fuzzy matching
- Users prefer natural language over exact commands

### Conflicts With
- CLI-style exact command interfaces
- Strict parsing approaches that eliminate ambiguity
- Frameworks with formal skill invocation syntax

### Related Patterns
- Menu systems with code/number/fuzzy input acceptance
- Fuzzy document discovery across workflows
- Natural language exit detection in Party Mode
- Approximate skill activation triggers

### Related Interceptions
- "DO NOT invent capabilities on the fly" as boundary on fuzzy matching
- Exact registered name invocation as precision enforcement after fuzzy matching

### Theory Linkage
- LLM as natural language router between fuzzy user intent and exact system operations
