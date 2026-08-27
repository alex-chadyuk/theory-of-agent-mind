# Pattern: Interface-First Task Ordering

## Metadata
- **Framework**: get-shit-done
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-30

## Source Evidence

### Primary Source
- **File**: agents/gsd-planner.md
- **Lines**: 212-220
- **Quote**:
> Interface-First Task Ordering
> When a plan creates new interfaces consumed by subsequent tasks:
> 1. First task: Define contracts — Create type files, interfaces, exports
> 2. Middle tasks: Implement — Build against the defined contracts
> 3. Last task: Wire — Connect implementations to consumers
> This prevents the "scavenger hunt" anti-pattern where executors explore the codebase to understand contracts. They receive the contracts in the plan itself.

### Additional Occurrences
- agents/gsd-planner.md, lines 487-548: Extended interface context section — "Key insight: The difference between handing a contractor blueprints versus telling them 'build me a house.'" Includes grep commands for extracting interfaces and embedding them in plan context sections.

## Pattern Description

Within a plan, tasks are ordered so that interface definitions (types, contracts, exports) come first, implementations second, and wiring (connecting components to consumers) last. This ensures that executor agents working on implementation tasks have the contracts available in their plan context, eliminating the need to explore the codebase to discover how components should interact.

## Underlying Theory

Executor agents work in fresh contexts with limited knowledge of the broader codebase. Without explicit interface definitions, executors must spend context budget exploring the codebase to understand contracts — the "scavenger hunt" anti-pattern. This wastes context (contributing to context rot) and risks misunderstanding interfaces (leading to wiring failures). By front-loading interface definitions, the planner acts as the architectural intelligence that the executor doesn't need to recreate.

## Mechanism

### Structure
1. **Define contracts** (Task 1): Create type files, interfaces, exports
2. **Implement** (Tasks 2-N): Build against the defined contracts
3. **Wire** (Final task): Connect implementations to consumers

### Enforcement
Prompt text in the planner agent. Reinforced by the interface context extraction commands (grep for exports/interfaces/types) that the planner runs to embed interfaces directly into plan context sections.

### Variations
- When a plan USES existing code: planner extracts interfaces from the codebase and embeds them in `<interfaces>` blocks
- When a plan CREATES new interfaces consumed by other plans: interfaces are defined in Task 1 and referenced via `@file` in dependent plans
- Skip conditions: Self-contained plans (creates everything from scratch), pure configuration, Level 0 discovery

## Cross-References

### Relies On Assumptions
- Plans are sufficient prompts (interfaces in the plan eliminate need for codebase exploration)
- Fresh context per agent (executors don't have prior context about the codebase)

### Protected By Interceptions
- Specificity self-test ("Could a different Claude instance execute without asking clarifying questions?")

### Composes With Patterns
- Vertical slices over horizontal layers (interface-first ordering happens within each vertical slice)
- Context budget estimation (interface definition tasks consume less context than implementation)
- Mandatory initial read (file references in plans load interface context)

### Instances Across Frameworks
- Superpowers uses controller-worker where the controller constructs context — similar principle of providing information upfront, but less formalized around interface contracts specifically.
