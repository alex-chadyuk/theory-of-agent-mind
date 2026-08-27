# Pattern: Analogical Reuse Search

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: analogical-reasoning
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-simplify.md
- **Lines**: 22-27
- **Quote**:
> ### Agent 1: Code Reuse Review
>
> For each change:
>
> 1. **Search for existing utilities and helpers** that could replace newly written code. Look for similar patterns elsewhere in the codebase — common locations are utility directories, shared modules, and files adjacent to the changed ones.
> 2. **Flag any new function that duplicates existing functionality.** Suggest the existing function to use instead.
> 3. **Flag any inline logic that could use an existing utility** — hand-rolled string manipulation, manual path handling, custom environment checks, ad-hoc type guards, and similar patterns are common candidates.

### Additional Occurrences

**Plan mode reuse search** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 27-29):
> Focus on understanding the user's request and the code associated with their request. Actively search for existing functions, utilities, and patterns that can be reused — avoid proposing new code when suitable implementations already exist.

**Plan agent reuse search** (system-prompts/agent-prompt-plan-mode-enhanced.md, lines 47-48):
> Find existing patterns and conventions using Glob, Grep, and Read
> Identify similar features as reference

**Simplify reuse examples** (system-prompts/skill-simplify.md, lines 25-27):
> hand-rolled string manipulation, manual path handling, custom environment checks, ad-hoc type guards, and similar patterns are common candidates.

## Pattern Description

Claude Code structurally embeds analogical reuse search at two points in every implementation workflow. In plan mode (before implementation), the agent is required to "actively search for existing functions, utilities, and patterns that can be reused." After implementation, a dedicated Code Reuse Review agent is spawned to find duplication against existing codebase patterns.

The pattern is not a guideline to "prefer reuse" — it is a structural mandate with a dedicated agent role (Agent 1 in the Simplify skill) whose entire purpose is analogical search. The reuse agent receives the full diff and searches specifically for: new functions that duplicate existing functionality, inline logic that could use existing utilities, and hand-rolled implementations of patterns already present in the codebase.

The taxonomy of common duplication targets (hand-rolled string manipulation, manual path handling, custom environment checks, ad-hoc type guards) encodes prior knowledge about what LLMs tend to implement from scratch even when existing utilities exist.

## Underlying Theory

LLMs generate code by predicting what plausible code looks like in context. When asked to implement a feature, the model generates the feature inline rather than first searching the codebase for analogous implementations — searching is a separate, non-obvious cognitive step that requires explicitly knowing "there might be something here already." The default is generation, not search.

This produces systematic duplication: LLMs write hand-rolled utility code because writing utility code is on-distribution, while searching for and reusing existing utilities requires an active search step that the model will skip unless instructed. The reuse agent's checklist (string manipulation, path handling, type guards) names the specific categories where this failure is most common.

## Mechanism

### Structure
Post-implementation (Simplify):
1. Code Reuse Review agent receives the full diff
2. Agent searches: utility directories, shared modules, adjacent files
3. Agent flags: new functions duplicating existing, inline logic duplicating utilities
4. Coordinator fixes each finding

Pre-implementation (Plan mode):
1. Phase 1 Explore agents search for existing implementations while exploring
2. Plan agents are instructed to identify similar features as reference
3. Explicit instruction: "avoid proposing new code when suitable implementations already exist"

### Enforcement
- Dedicated agent role (Agent 1: Code Reuse Review) with a specific checklist
- Pre-implementation requirement in plan mode: "actively search for existing functions, utilities, and patterns"
- Taxonomy of common duplication targets embeds prior knowledge about where LLMs tend to duplicate
- Findings must be fixed, not argued with ("fix each issue directly")

### Variations
- **Pre-implementation**: Explore agents search for existing implementations; Plan agents identify similar features
- **Post-implementation**: Dedicated Reuse Review agent; structural in the Simplify skill
- **Plan mode**: lighter variant — "avoid proposing new code when suitable implementations already exist"

## Cross-References

### Relies On Assumptions
- LLMs generate code by default rather than searching for existing implementations
- The categories of common LLM-generated duplication (string manipulation, type guards, etc.) are predictable
- Analogical search requires explicit structural mandate, not just instruction to "prefer reuse"

### Protected By Interceptions
- Simplify skill is a mandatory post-implementation phase, not optional
- Findings must be fixed, not argued with (prevents rationalization of duplication)

### Composes With Patterns
- fan-out/fan-in (Simplify spawns parallel review agents; reuse agent is one of three)
- phase-gated-decomposition (reuse search happens in Phase 1 explore and again post-implementation)
- incremental-delivery (finding reuse opportunities before implementing prevents over-engineering)

### Instances Across Frameworks
- **BMAD**: anti-bias-protocol searches for prior context but for correctness, not reuse
- No other analyzed framework has a dedicated post-implementation agent role specifically for analogical reuse search
