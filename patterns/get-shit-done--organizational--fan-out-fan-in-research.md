# Pattern: Fan-Out/Fan-In Research Synthesis

## Metadata
- **Framework**: get-shit-done
- **Domain**: organizational
- **Pattern Type**: fan-out-fan-in
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-project-researcher.md
- **Lines**: 1-15
- **Quote**:
> Domain ecosystem research pre-roadmap. Produces STACK.md, FEATURES.md, ARCHITECTURE.md, PITFALLS.md

### Additional Occurrences
- **agents/gsd-research-synthesizer.md** — Dedicated agent that "distills parallel research into actionable findings" producing SUMMARY.md.
- **commands/gsd/new-project.md** — Spawns 4 parallel researchers (stack, features, architecture, pitfalls) then a synthesizer.
- **agents/gsd-phase-researcher.md** — Per-phase variant producing RESEARCH.md consumed by the planner.

## Pattern Description

Before creating plans, GSD dispatches multiple research agents in parallel, each investigating a different dimension of the problem space. For new projects, 4 agents research simultaneously: technology stack options, feature landscape, architectural patterns, and common pitfalls. After all complete, a synthesizer agent merges their outputs into a unified SUMMARY.md. For individual phases, a single phase-researcher produces RESEARCH.md. The research outputs become required reading for the planner agent, ensuring plans are grounded in domain knowledge rather than the LLM's training data alone.

## Underlying Theory

LLM training data may be stale, incomplete, or biased toward popular approaches. Research agents with web access can discover current best practices, specific library APIs, and known pitfalls. Parallelizing the research across dimensions (stack/features/architecture/pitfalls) prevents any single agent from being overwhelmed or biased by its research order. The synthesizer ensures the planner gets a coherent summary rather than 4 raw reports.

## Mechanism

### Structure
1. **Fan-out**: Spawn 4 research agents in parallel:
   - Stack researcher → STACK.md (technologies, versions, alternatives)
   - Features researcher → FEATURES.md (table stakes, differentiators, anti-features)
   - Architecture researcher → ARCHITECTURE.md (patterns, structure, data flow)
   - Pitfalls researcher → PITFALLS.md (common mistakes, prevention, recovery costs)
2. **Wait**: All 4 complete (write files to `.planning/research/`)
3. **Fan-in**: Spawn synthesizer agent → SUMMARY.md (unified findings)
4. SUMMARY.md fed to roadmapper and planner agents

### Enforcement
- **Configurable**: `workflow.research: true|false` in config.json — default enabled
- **Structural**: Planner's init context includes RESEARCH.md/SUMMARY.md in file list
- **Agent design**: Synthesizer sees all 4 research outputs, resolves contradictions

### Variations
- **New project**: 4-agent parallel research with synthesizer
- **Phase research**: Single gsd-phase-researcher produces RESEARCH.md
- **Advisor research**: gsd-advisor-researcher for single gray-area decisions
- **UI research**: gsd-ui-researcher for frontend design contracts

## Cross-References

### Relies On Assumptions
- Web search provides more current/accurate info than LLM training data
- Different research dimensions are independent enough for parallelism
- Synthesis adds value over raw research reports

### Protected By Interceptions
- None directly — research is additive, not guarded

### Composes With Patterns
- Thin orchestrator delegation (orchestrator dispatches researchers)
- Wave-based parallel execution (researchers run as parallel wave)
- Dream extraction questioning (questioning output guides research direction)

### Instances Across Frameworks
- Superpowers doesn't include research agents — planning uses only the LLM's training data and the existing codebase.
