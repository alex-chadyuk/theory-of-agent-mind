# Pattern: No-Premature-Abstraction Self-Interrogation

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: self-interrogation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-simplify.md
- **Lines**: 28-51
- **Quote**:
> ### Agent 2: Code Quality Review
>
> Review the same changes for hacky patterns:
>
> 1. **Redundant state**: state that duplicates existing state, cached values that could be derived, observers/effects that could be direct calls
> 2. **Parameter sprawl**: adding new parameters to a function instead of generalizing or restructuring existing ones
> 3. **Copy-paste with slight variation**: near-duplicate code blocks that should be unified with a shared abstraction
> 4. **Leaky abstractions**: exposing internal details that should be encapsulated, or breaking existing abstraction boundaries
> 5. **Stringly-typed code**: using raw strings where constants, enums (string unions), or branded types already exist in the codebase
> 6. **Unnecessary JSX nesting**: wrapper Boxes/elements that add no layout value
> 7. **Unnecessary comments**: comments explaining WHAT the code does... narrating the change, or referencing the task/caller — delete; keep only non-obvious WHY

### Additional Occurrences

**Framework report reference to no-premature-abstractions prompt**:
> system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md — Assumes "three similar lines is better than a premature abstraction" is a reliable heuristic. No abstractions for one-time use, no compatibility hacks (delete unused code instead), no unnecessary error handling for impossible scenarios, no unnecessary additions beyond what was asked.

**Efficiency review for over-engineering** (system-prompts/skill-simplify.md, lines 42-50):
> 1. **Unnecessary work**: redundant computations, repeated file reads, duplicate network/API calls, N+1 patterns
> 2. **Missed concurrency**: independent operations run sequentially when they could run in parallel
> 3. **Hot-path bloat**: new blocking work added to startup or per-request/per-render hot paths
> 4. **Overly broad operations**: reading entire files when only a portion is needed

## Pattern Description

After every implementation, Claude Code mandates a quality self-interrogation via the Code Quality Review agent (Agent 2 in the Simplify skill). This agent is given the full diff and interrogates it specifically against a taxonomy of LLM-typical quality failures: redundant state, parameter sprawl, copy-paste variation, leaky abstractions, stringly-typed code, unnecessary nesting, and unnecessary comments.

The taxonomy is precise and LLM-specific. "Unnecessary comments" targets the LLM pattern of narrating changes in comments ("Added null check for the edge case mentioned in the task"). "Stringly-typed code" targets the LLM pattern of using raw strings where the codebase has established enum-like constants. These are not general code quality concerns — they are the specific failure signatures of LLM-generated code.

A companion no-premature-abstractions module further constrains output: three similar lines is better than a premature abstraction, no abstractions for one-time use, no compatibility hacks, no unnecessary additions beyond what was asked. The interrogation is bidirectional: avoid both under-abstraction (copy-paste) and over-abstraction (helper for hypothetical future requirements).

## Underlying Theory

LLMs generate code that looks polished at the local level but often fails at the codebase level. Comments explain what code does (because explaining code is on-distribution for documentation contexts). Parameters are added rather than refactored (because adding is simpler than restructuring). State is duplicated when derivation would be more maintainable (because duplication is more explicit and easier to generate).

The quality review agent's taxonomy is a map of where LLM generation diverges from experienced-developer judgment. Without this explicit interrogation, these patterns survive to production because they are locally plausible — each pattern looks reasonable in isolation. The interrogation makes them visible by providing a checklist that specifically targets the divergence between "locally plausible" and "codebase-consistent."

## Mechanism

### Structure
Post-implementation quality interrogation:
1. Code Quality Review agent receives the full diff
2. Agent checks against seven-item taxonomy
3. Each item in the taxonomy targets a specific LLM generation failure pattern
4. Agent produces a list of findings
5. Coordinator fixes each finding without arguing
6. False positives are noted and skipped, not defended

Anti-pattern taxonomy (Agent 2 checklist):
- Redundant state / derivable state
- Parameter sprawl
- Copy-paste with slight variation
- Leaky abstractions
- Stringly-typed code
- Unnecessary JSX nesting
- Unnecessary comments (only keep non-obvious WHY)

### Enforcement
- Dedicated agent role (Agent 2: Code Quality Review) makes interrogation mandatory
- Specific taxonomy forces engagement with LLM-specific patterns, not just general quality
- "Fix each issue directly" — findings must be actioned, not argued
- "If a finding is a false positive or not worth addressing, note it and move on — do not argue with the finding, just skip it" — prevents rationalization

### Variations
- **Post-implementation Simplify**: full three-agent review including quality (this pattern)
- **Pre-implementation**: no-premature-abstractions module applies the anti-over-engineering half during planning
- The quality review also includes the Efficiency Review (Agent 3) which addresses efficiency-specific LLM failure patterns

## Cross-References

### Relies On Assumptions
- LLMs have specific, predictable quality failure signatures that differ from general code quality concerns
- Commenting style, parameter handling, and state management are systematically different in LLM-generated code
- A named taxonomy is more effective than generic quality instructions because it provides detection targets
- The interrogation must be mandatory (not optional) because LLMs will not self-identify these patterns spontaneously

### Protected By Interceptions
- "Do not argue with the finding, just skip it" prevents rationalization of LLM-typical patterns
- The three-agent structure makes quality review a mandatory phase, not a heuristic

### Composes With Patterns
- fan-out/fan-in (Agent 2 is one of three parallel Simplify agents)
- analogical-reuse-search (Agent 1's reuse findings and Agent 2's quality findings are aggregated together)
- read-before-write (understanding context prevents redundant state and leaky abstractions)

### Instances Across Frameworks
- **BMAD**: anti-bias-protocol, exhaustive-path-enumeration
- **Superpowers**: anti-rationalization-defense
- Claude Code's specific taxonomy of LLM-typical quality failures (stringly-typed, task-narrator comments, parameter sprawl) is unique — other frameworks address general quality, not LLM-specific quality signatures
