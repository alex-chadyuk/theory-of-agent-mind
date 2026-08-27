# Assumption: LLM Instruction Fidelity Requires Systematic Repetition Across All Entry Points

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 22
- **Quote**:
> You **MUST** consider the user input before proceeding (if not empty).

### Supporting Evidence
- **File**: templates/commands/clarify.md, line 19 -- Identical "You **MUST** consider the user input" directive.
- **File**: templates/commands/plan.md, line 25 -- Same directive.
- **File**: templates/commands/tasks.md, line 14 -- Same directive.
- **File**: templates/commands/implement.md, line 14 -- Same directive.
- **File**: templates/commands/checklist.md, line 34 -- Same directive.
- **File**: templates/commands/analyze.md, line 14 -- Same directive.
- **File**: templates/commands/constitution.md, line 15 -- Same directive.
- All 8 core commands include identical boilerplate: User Input block, extension hook check blocks (before/after), and prerequisite script execution. This systematic repetition reveals an assumption about instruction-following reliability.

## The Assumption

Spec Kit assumes that LLMs do not reliably carry behavioral requirements from one context into another. Each command template must independently re-state all cross-cutting requirements (user input primacy, extension hook checking, script execution) because the framework cannot assume the agent "remembers" or "inherits" these obligations from prior commands or a global configuration. This contrasts with Superpowers (which injects global instructions via a session-start hook) and Get-Shit-Done (which uses .claude/CLAUDE.md for persistent rules). Spec Kit's approach treats each command invocation as a fresh context that must be self-sufficient.

## Why This Is an Assumption

Some frameworks assume a persistent instruction context (CLAUDE.md, system prompts, session hooks) that carries forward between commands. Spec Kit instead assumes that every command template is the ONLY instruction the agent has. This is a conservative assumption about instruction fidelity: rather than trusting the LLM to maintain obligations across context boundaries, each template encodes all obligations locally. A framework making the opposite assumption would define cross-cutting rules once in a global file and trust the agent to apply them to every command.

## Implications

This assumption causes significant template bloat: approximately 30-40 lines of every command template are identical boilerplate (user input handling, before-hooks, after-hooks). For 8 commands, this means ~240-320 lines of duplicated instruction text. However, it provides high reliability: each command is self-contained and does not depend on external context. It also makes the framework more portable across agents -- agents that do not support global instruction files still receive the full instruction set in each command.

## Dependencies and Conflicts

### Depends On
- LLMs process template text at invocation time with reasonable fidelity
- Repetition within a single command template is effective (bold, caps, structural emphasis)
- Template text is positioned where the LLM's attention is strongest (beginning of context)

### Conflicts With
- Superpowers' session-start hook injection model (assumes persistent global instructions)
- Get-Shit-Done's CLAUDE.md precedence model (assumes rules carry across commands)
- The cost of context consumption from duplicated boilerplate

### Related Patterns
- Template-before-generation (each template is self-contained)
- Prerequisite-script-execution (repeated in every command)
- Extension-hook-injection (repeated in every command)

### Related Interceptions
- User input primacy (appears in all 8 commands as identical text)
- Extension hook checking (appears in all 8 commands with before/after variants)

### Theory Linkage
- This reflects a compliance theory positioned toward the structural end: rather than persuading the LLM to follow rules through authority or commitment, the framework structurally ensures rules are present in every context where they might be needed.
