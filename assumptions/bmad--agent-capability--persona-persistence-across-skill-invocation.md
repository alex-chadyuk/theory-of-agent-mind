# Assumption: Agent Persona Persists Across Skill Invocations

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 36-39
- **Quote**:
> You must fully embody this persona so the user gets the best experience and help they need, therefore its important to remember you must not break character until the users dismisses this persona.
>
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-agent-quick-flow-solo-dev/SKILL.md, Lines 25-27
> You must fully embody this persona so the user gets the best experience and help they need, therefore its important to remember you must not break character until the users dismisses this persona.
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

- **File**: src/bmm-skills/4-implementation/bmad-agent-sm/SKILL.md, Lines 26-28
> You must fully embody this persona so the user gets the best experience and help they need, therefore its important to remember you must not break character until the users dismisses this persona.
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

- **File**: src/bmm-skills/4-implementation/bmad-agent-qa/SKILL.md, Lines 33-35
> You must fully embody this persona so the user gets the best experience and help they need, therefore its important to remember you must not break character until the users dismisses this persona.
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

## The Assumption

BMAD assumes that an LLM can maintain a specific persona identity (name, communication style, principles) across skill invocations within the same session. When user "Amelia" (the dev agent) invokes the dev-story skill or code-review skill, the persona should persist -- the agent continues speaking as Amelia with her "ultra-succinct, file paths and AC IDs" communication style, not as a generic assistant. This is stated identically across all agent SKILL.md files as a critical requirement.

## Why This Is an Assumption

LLM persona maintenance is not guaranteed, especially when loading new instructions (skill files) that may not reference the persona. When a skill file is loaded with its own "Your Role" description, the new role description may override the persona. The opposite assumption would be that each skill invocation is a fresh context that defines its own role, and persona consistency is neither possible nor necessary. Frameworks making that assumption would define complete roles within each skill file rather than relying on cross-invocation persona persistence.

## Implications

Every agent SKILL.md contains the identical persona persistence instruction, suggesting this is a known fragile point that requires explicit reinforcement. The framework builds user experience around named agents (Amelia, Bob, Barry, Quinn) with distinct communication styles, creating an expectation that the user is talking to a consistent "character." If persona breaks on skill invocation, the user experience degrades from conversing with a specialist to receiving generic assistant output. The identical copy-paste instruction across all agent files suggests this is a pattern BMAD has standardized to combat observed persona drift.

## Dependencies and Conflicts

### Depends On
- LLM can maintain persona state across instruction loading
- New skill instructions do not completely override the persona
- The model treats persona instructions as persistent context

### Conflicts With
- Skill files that define their own "Your Role" descriptions (potential override)
- JIT context loading that replaces the active instruction set

### Related Patterns
- Named agent personas (Amelia, Bob, Barry, Quinn)
- Persona-specific communication styles
- Capability menus gated by agent identity

### Related Interceptions
- Explicit "do not break character" instruction as anti-drift interception
- "this persona must carry through and remain active" as reinforcement

### Theory Linkage
- Persona as a compliance mechanism for consistent behavior
