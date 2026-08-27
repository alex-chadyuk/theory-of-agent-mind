# Pattern: Constitution as Amortized One-Time Investment

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: spec-driven.md
- **Lines**: 276-278
- **Quote**:
> At the heart of SDD lies a constitution -- a set of immutable principles that govern how specifications become code. The constitution (`memory/constitution.md`) acts as the architectural DNA of the system, ensuring that every generated implementation maintains consistency, simplicity, and quality.

### Additional Occurrences
- **templates/commands/plan.md, lines 67-70**: `Fill Constitution Check section from constitution... Evaluate gates (ERROR if violations unjustified)... Re-evaluate Constitution Check post-design` -- the constitution is loaded and checked during every plan execution.
- **templates/commands/analyze.md, lines 23-25**: `**Constitution Authority**: The project constitution (`/memory/constitution.md`) is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL and require adjustment of the spec, plan, or tasks -- not dilution, reinterpretation, or silent ignoring of the principle.`
- **knowledge-base/frameworks/spec-kit.md, lines 198-200**: "Constitution -- 'non-negotiable' (analyze.md: 'Constitution conflicts are automatically CRITICAL')"
- **spec-driven.md, lines 385-396**: `Section 4.2: Amendment Process: Modifications to this constitution require: - Explicit documentation of the rationale for change - Review and approval by project maintainers - Backwards compatibility assessment`
- **README.md, lines 111-119**: The constitution is created once during project initialization and governs all subsequent features.

## Pattern Description

The constitution command (`/speckit.constitution`) is executed once at project initialization, creating a set of governing principles stored in `.specify/memory/constitution.md`. This single investment is then amortized across every feature the project builds: every plan must pass constitution checks, every analysis flags constitution violations as CRITICAL, and every implementation is constrained by constitutional gates.

The economic structure is: high upfront cost (defining principles), near-zero marginal cost per feature (reading and checking against existing principles), cumulative value that increases with each feature (more features constrained = more consistency). The amendment process imposes additional cost to change the constitution, creating a deliberate friction against casual modification.

This is a classic fixed-cost investment pattern: the cost of creating the constitution is paid once, but the benefit (architectural consistency, quality guarantees, reduced decision fatigue) is realized across the entire project lifetime.

## Underlying Theory

Without a constitution, each feature's planning phase would need to re-derive architectural principles from scratch. This creates two problems:

1. **Decision fatigue**: The agent must make the same architectural choices repeatedly, potentially making inconsistent choices across features.
2. **Drift risk**: Without a fixed reference point, incremental feature additions gradually drift from the original architectural vision.

The constitution solves both by encoding decisions once and enforcing them perpetually. The economic insight is that the cost of one careful deliberation about principles is far lower than the cost of many hurried per-feature deliberations, even if the one-time cost is high in isolation.

The amendment process's friction (documented rationale, maintainer approval, backwards compatibility assessment) is itself an economic mechanism: it ensures that changes to the constitution are only made when the benefit exceeds the cost of updating all downstream artifacts.

## Mechanism

### Structure
```
Phase 0 (one-time):
  /speckit.constitution -> creates memory/constitution.md
  Cost: high (deliberate principle definition)
  Frequency: once per project (with rare amendments)

Phase N (per feature):
  /speckit.plan -> loads constitution -> checks compliance -> gates on violations
  /speckit.analyze -> loads constitution -> flags violations as CRITICAL
  Cost: low (reading and pattern-matching against existing document)
  Frequency: every feature
```

### Enforcement
- **plan.md**: Constitution Check section must be filled; gates ERROR on unjustified violations
- **analyze.md**: Constitution conflicts are automatically CRITICAL severity
- **Amendment process**: Requires documented rationale, maintainer review, backwards compatibility assessment

### Variations
- **Lean constitution**: Minimal principles for small projects (lower upfront cost, lower per-feature benefit)
- **Detailed constitution**: Comprehensive principles for enterprise projects (higher upfront cost, higher per-feature benefit)
- **No constitution**: The framework recommends but does not strictly require a constitution. Without one, the plan and analyze commands have no constitutional gates to check.

## Cross-References

### Relies On Assumptions
- That architectural principles are stable enough to encode once and enforce repeatedly
- That the cost of constitutional compliance checking is low relative to the cost of inconsistent architectural decisions
- That teams can articulate their principles clearly enough for LLM pattern-matching

### Protected By Interceptions
- Plan.md's ERROR on unjustified constitutional violations prevents silent drift
- Analyze.md's CRITICAL severity classification for constitutional conflicts ensures visibility
- The amendment process's friction prevents casual erosion of principles

### Composes With Patterns
- spec-kit--economic--specification-heavy-implementation-light (the constitution front-loads architectural decisions)
- spec-kit--economic--optional-quality-layers (analyze command amplifies constitution enforcement)
- spec-kit--cognitive--uncertainty-bounding (constitution reduces the space of decisions the agent must make per feature)

### Instances Across Frameworks
- **Superpowers**: Uses a three-tier instruction hierarchy (System Prompt > CLAUDE.md > User) that functions similarly to a constitution, but it is defined by the framework author rather than the project team. There is no per-project constitution mechanism.
- **Get-Shit-Done (GSD)**: Has no explicit constitution concept. Architectural consistency is maintained through the orchestrator's system prompt and deviation rules, which are framework-level rather than project-level.

### Theory Linkage
Implements the economic concept of fixed vs. variable costs applied to architectural governance. The constitution converts a variable per-feature cost (architectural decision-making) into a fixed one-time cost (principle definition) plus a low variable cost (compliance checking). This reduces the total cost of governance as the number of features increases.

## Economic Attributes
- **Cost Tier**: high one-time, low per-feature (amortized cost decreases as feature count increases)
- **When to Skip**: Very small projects (1-2 features) where the amortization period is too short to justify the upfront investment. The README shows constitution as the first step, implying it is expected for all non-trivial projects.
- **Tradeoff**: Architectural consistency and reduced decision fatigue across all features. Sacrifices flexibility -- the amendment friction means rapid architectural pivots are expensive. Projects that need to experiment with different architectural approaches may find the constitution constraining.
