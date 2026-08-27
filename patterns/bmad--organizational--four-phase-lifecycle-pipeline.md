# Pattern: Four-Phase Lifecycle Pipeline

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: pipeline
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/reference/workflow-map.md
- **Lines**: 8-9, 22-73
- **Quote**:
> The BMM system builds that context progressively across 4 distinct phases - each phase, and multiple workflows optionally within each phase, produce documents that inform the next, so agents always know what to build and why.
>
> ## Phase 1: Analysis (Optional)
> [brainstorming, research, product brief, PRFAQ]
>
> ## Phase 2: Planning
> [create PRD, create UX design]
>
> ## Phase 3: Solutioning
> [create architecture, create epics and stories, check implementation readiness]
>
> ## Phase 4: Implementation
> [sprint planning, create story, dev story, code review, correct course, sprint status, retrospective]
>
> ## Quick Flow (Parallel Track)
> Skip phases 1-3 for small, well-understood work.

### Additional Occurrences

**Module help CSV phase column** (src/bmm-skills/module-help.csv):
Each skill has a `phase` column: `1-analysis`, `2-planning`, `3-solutioning`, `4-implementation`, or `anytime`.

**Phase dependencies** (src/bmm-skills/module-help.csv, `after` and `before` columns):
> bmad-create-architecture,CA,Guided workflow to document technical decisions.,,3-solutioning,,,true
> bmad-create-epics-and-stories,CE,,,3-solutioning,bmad-create-architecture,,true
> bmad-check-implementation-readiness,IR,,,,3-solutioning,bmad-create-epics-and-stories,,true

**Context management** (docs/reference/workflow-map.md, lines 76-78):
> Each document becomes context for the next phase. The PRD tells the architect what constraints matter. The architecture tells the dev agent which patterns to follow. Story files give focused, complete context for implementation.

## Pattern Description

BMAD organizes the entire software development lifecycle into four sequential phases, each producing artifacts that constrain the next:

1. **Analysis** (Optional): Brainstorming, research, product briefs, PRFAQ. Explores the problem space.
2. **Planning**: PRD creation, UX design. Defines what to build and for whom.
3. **Solutioning**: Architecture, epics/stories, implementation readiness check. Decides how to build it.
4. **Implementation**: Sprint planning, story creation/execution, code review, retrospective. Builds it.

Each phase's outputs become mandatory context for the next phase. The PRD constrains architecture decisions; architecture constrains story decomposition; stories constrain implementation. This progressive context-building ensures that by the time an agent implements code, it has a clear chain of decisions from product vision through to specific tasks.

The "Quick Flow" parallel track allows skipping phases 1-3 for small, well-understood work, acknowledging that full lifecycle ceremony is not always justified.

## Underlying Theory

Without progressive constraint-building, agents make inconsistent decisions. A developer agent without architecture context might choose different libraries per story. An architect without PRD context might over- or under-engineer solutions. The four-phase pipeline ensures each decision layer is established before the next layer builds on it.

The phase structure mirrors traditional agile methodology but is adapted for LLM agents. Where human teams internalize context through meetings and tribal knowledge, LLM agents need explicit documents. The artifact cascade substitutes for team memory.

## Mechanism

### Structure
1. Phase 1 (optional): Produces research findings, product brief, or PRFAQ
2. Phase 2: Produces PRD and optionally UX spec
3. Phase 3: Produces architecture, epics/stories, implementation readiness report
4. Phase 4: Produces sprint status, story files, working code, review results
5. Quick Flow: Single workflow (quick-dev) that handles clarify-plan-implement-review in one pass

### Enforcement
- Phase metadata in module-help.csv marks each skill's phase
- `after` column in module-help.csv defines explicit dependencies
- `required` column marks mandatory workflows (PRD, architecture, epics/stories, readiness, sprint planning, create-story, dev-story)
- Implementation readiness check serves as a gate between phase 3 and phase 4
- Quick Flow provides an escape hatch for work that does not need full ceremony

### Variations
- **Full lifecycle**: All 4 phases with multiple workflows per phase
- **Minimal lifecycle**: Phase 2 (PRD) + Phase 3 (architecture, epics) + Phase 4 (implementation)
- **Quick Flow**: Single unified workflow bypassing phases 1-3
- **Anytime skills**: document-project, generate-project-context, quick-dev, correct-course can run at any phase

## Cross-References

### Relies On Assumptions
- Agents need explicit documents to maintain consistency across decisions
- Each phase's outputs meaningfully constrain subsequent phases
- Full lifecycle ceremony is not always justified (Quick Flow escape)
- Progressive context building produces better results than ad-hoc implementation

### Protected By Interceptions
- Implementation readiness gate (READY/NEEDS WORK/NOT READY) between phase 3 and 4
- Phase dependencies in module-help.csv prevent running solutioning before planning
- Required workflow marking ensures critical steps are not skipped

### Composes With Patterns
- Artifact cascade (phase outputs constrain next phase)
- Review gates (implementation readiness, code review)
- Context window pressure management (each phase produces focused context)
- Cost-quality tradeoffs (Quick Flow as lightweight alternative)

### Instances Across Frameworks
- **Superpowers**: pipeline-with-hard-gates defines a similar phased approach (design -> plan -> execute -> review) but with 4 skill-level phases rather than lifecycle phases
- **Get-Shit-Done**: No explicit lifecycle phases; uses plan-check-replan as its organizational unit
- BMAD's four-phase lifecycle with explicit artifact dependencies and the Quick Flow escape hatch is the most complete lifecycle pipeline observed across all frameworks
