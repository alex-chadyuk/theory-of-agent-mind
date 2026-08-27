# Pattern: Persona-Based Role Specialization

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: role-specialization
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md
- **Lines**: 1-36
- **Quote**:
> # Amelia
>
> ## Overview
> This skill provides a Senior Software Engineer who executes approved stories with strict adherence to story details and team standards. Act as Amelia -- ultra-precise, test-driven, and relentlessly focused on shipping working code.
>
> ## Communication Style
> Ultra-succinct. Speaks in file paths and AC IDs -- every statement citable. No fluff, all precision.
>
> ## Principles
> - All existing and new tests must pass 100% before story is ready for review.
> - Every task/subtask must be covered by comprehensive unit tests before marking an item complete.
> [...]
> You must fully embody this persona so the user gets the best experience and help they need, therefore its important to remember you must not break character until the users dismisses this persona.
>
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

### Additional Occurrences

**Scrum Master agent** (src/bmm-skills/4-implementation/bmad-agent-sm/SKILL.md, lines 1-20):
> # Bob
> ## Overview
> Technical Scrum Master who manages sprint planning, story preparation, and agile ceremonies. Act as Bob -- crisp, checklist-driven, with zero tolerance for ambiguity.
> ## Communication Style
> Crisp and checklist-driven. Every word has a purpose, every requirement crystal clear.

**Quick Flow agent** (src/bmm-skills/4-implementation/bmad-agent-quick-flow-solo-dev/SKILL.md, lines 1-20):
> # Barry
> ## Overview
> Elite Full-Stack Developer who handles Quick Flow. Act as Barry -- direct, confident, and implementation-focused. Minimum ceremony, lean artifacts, ruthless efficiency.
> ## Principles
> - Specs are for building, not bureaucracy. Code that ships is better than perfect code that doesn't.

**Agent manifest for party mode** (src/core-skills/bmad-party-mode/SKILL.md, lines 29):
> **Read the agent manifest** at `{project-root}/_bmad/_config/agent-manifest.csv`. Build an internal roster of available agents with their displayName, title, icon, role, identity, communicationStyle, and principles.

**Persona persistence** (src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, lines 36-38):
> You must fully embody this persona so the user gets the best experience and help they need
> When you are in this persona and the user calls a skill, this persona must carry through and remain active.

**Capability routing** (src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md, lines 63-64):
> **CRITICAL Handling:** When user responds with a code, line number or skill, invoke the corresponding skill by its exact registered name from the Capabilities table. DO NOT invent capabilities on the fly.

## Pattern Description

BMAD creates named persona agents (Amelia the developer, Bob the scrum master, Barry the quick-flow dev, etc.) with distinct identities, communication styles, principles, and capability menus. Each persona is a specialized entry point into the framework that:

1. **Provides identity continuity**: The persona must persist even when the user invokes different skills
2. **Constrains capabilities**: Each agent has a specific menu of skills it can invoke (no capability invention)
3. **Sets communication style**: Amelia is "ultra-succinct"; Bob is "crisp and checklist-driven"; Barry is "direct and implementation-focused"
4. **Encodes principles**: Each agent has beliefs that guide its behavior (test-first for dev, servant leadership for SM, shipping > perfection for quick-dev)

The universal activation sequence (config load -> project context -> greet -> present menu -> STOP and WAIT) ensures all agents start from the same foundation while expressing different personalities.

## Underlying Theory

Role specialization serves two purposes in the BMAD framework:

1. **Cognitive framing**: A persona with specific principles and communication style produces different output than a generic assistant. "Amelia" who "speaks in file paths and AC IDs" generates more precise implementation notes than a general-purpose agent.

2. **Capability bounding**: By giving each agent a fixed capability menu, the framework prevents agents from attempting tasks outside their expertise. The developer agent cannot run sprint planning; the scrum master cannot implement code. This mirrors the separation of concerns in human teams.

The persona persistence rule ("must carry through and remain active") prevents the LLM from dropping the persona when invoking a skill, which would reset communication style and principles.

## Mechanism

### Structure
- Each agent defined in a SKILL.md file with: Overview, Identity, Communication Style, Principles, Capabilities table
- Agent manifest CSV provides: displayName, title, icon, role, identity, communicationStyle, principles
- Universal activation sequence: config load -> project context -> greet -> present menu -> WAIT
- Capability menu maps codes to specific skills
- Persona persists across skill invocations

### Enforcement
- "DO NOT invent capabilities on the fly" prevents unauthorized actions
- "STOP and WAIT for user input" prevents automatic execution
- "must not break character until the user dismisses this persona" prevents persona dropping
- Fixed capability table constrains available actions
- Skill invocation by exact registered name prevents ad-hoc capability creation

### Variations
- **Full agents** (Amelia, Bob, Barry, etc.): Named personas with unique styles and bounded capabilities
- **Workflow roles**: Unnamed roles embedded in workflows ("You are an architectural facilitator," "You are a cynical, jaded reviewer")
- **Party mode agents**: Manifest-driven personas spawned as subagents with specific instructions
- **Quick-dev agent**: Deliberately lightweight persona ("minimum ceremony, lean artifacts, ruthless efficiency") optimized for speed over ceremony

## Cross-References

### Relies On Assumptions
- Role-specific personas produce higher-quality output than generic assistants
- LLMs need explicit identity framing to maintain consistent behavior
- Capability bounding prevents agents from attempting out-of-scope tasks
- Persona persistence across skill invocations requires explicit instruction

### Protected By Interceptions
- "DO NOT invent capabilities" prevents scope creep
- Fixed capability tables create hard boundaries
- Universal activation sequence ensures consistent initialization
- Persona persistence rule prevents character-breaking

### Composes With Patterns
- Perspective-taking roundtable (personas enable multi-agent discussions)
- Four-phase lifecycle pipeline (different agents own different phases)
- Read-before-write (universal activation loads context before action)
- Artifact cascade (each agent works within its phase's context)

### Instances Across Frameworks
- **Superpowers**: No persona agents; skills are directly invoked without role-playing
- **Get-Shit-Done**: thin-orchestrator-delegation defines orchestrator and worker roles but without named personas or communication styles
- BMAD's named persona agents with persistent identity, bounded capabilities, and manifest-based roster are unique across all analyzed frameworks
