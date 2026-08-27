# Assumption: Developer Behavioral Style Significantly Affects Optimal Interaction

## Metadata
- **Framework**: get-shit-done
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/user-profiling.md
- **Lines**: 1-20
- **Quote**:
> 8-dimensional behavioral profiling system with detection heuristics for communication, decisions, explanations, debugging, UX philosophy, vendor philosophy, frustration triggers, and learning styles

### Supporting Evidence
- **File**: agents/gsd-user-profiler.md — Dedicated agent for analyzing session messages across behavioral dimensions.
- **File**: commands/gsd/profile-user.md — Command to generate developer profiles with `--questionnaire` and `--refresh` options.
- **File**: get-shit-done/templates/user-profile.md — Profile template with behavioral directives that shape agent interaction.

## The Assumption

GSD assumes that developers have stable, measurable behavioral styles across 8 dimensions, and that adapting the agent's interaction style to match these profiles meaningfully improves the development experience. This goes beyond simple "verbose vs. terse" preferences to include UX philosophy, vendor attitudes, frustration triggers, and learning styles. The framework assumes these dimensions can be reliably detected from session transcripts and that the resulting profile generalizes to future interactions.

## Why This Is an Assumption

Behavioral profiling assumes stability (developers don't change style day-to-day), detectability (session analysis can reliably classify behavior), and impact (adapting to profiles actually improves outcomes). A framework making the opposite assumption would treat all users uniformly or let them explicitly set preferences rather than inferring them. The 8 dimensions may over-fit to observed patterns without evidence that adaptation along all dimensions adds value.

## Implications

Creates a profiling pipeline (analyze sessions → generate profile → store in USER-PROFILE.md → inject into CLAUDE.md). The profile shapes agent tone, verbosity, decision presentation, debugging approach, and explanation depth. This is one of the most unusual features compared to other frameworks — most treat the agent's interaction style as fixed.

## Dependencies and Conflicts

### Depends On
- Users generate enough session data for reliable profiling
- Behavioral patterns are stable enough to generalize
- Profiled adaptations actually improve user satisfaction

### Conflicts With
- Frameworks that treat all users identically
- Privacy concerns about behavioral analysis

### Related Patterns
- Dream extraction questioning (also adapts to user communication style)
- AskUserQuestion with option format (interaction pattern shaped by profiling)

### Related Interceptions
- None directly — profiling is additive, not protective
