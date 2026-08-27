# Pattern: Artifact Cascade Context Chain

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/reference/workflow-map.md
- **Lines**: 76-78
- **Quote**:
> Each document becomes context for the next phase. The PRD tells the architect what constraints matter. The architecture tells the dev agent which patterns to follow. Story files give focused, complete context for implementation. Without this structure, agents make inconsistent decisions.

### Additional Occurrences

**Create-story exhaustive artifact loading** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 39-47):
> | Input | Description | Path Pattern(s) | Load Strategy |
> |-------|-------------|------------------|---------------|
> | prd | PRD (fallback) | whole/sharded | SELECTIVE_LOAD |
> | architecture | Architecture (fallback) | whole/sharded | SELECTIVE_LOAD |
> | ux | UX design (fallback) | whole/sharded | SELECTIVE_LOAD |
> | epics | Enhanced epics+stories file | whole/sharded | SELECTIVE_LOAD |

**Create-story architecture intelligence** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 251-269):
> **CRITICAL ARCHITECTURE EXTRACTION:**
> - **Technical Stack:** Languages, frameworks, libraries with versions
> - **Code Structure:** Folder organization, naming conventions, file patterns
> - **API Patterns:** Service structure, endpoint patterns, data contracts
> - **Database Schemas:** Tables, relationships, constraints relevant to story
> - **Security Requirements:** Authentication patterns, authorization rules

**Create-story previous story intelligence** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 227-233):
> **PREVIOUS STORY INTELLIGENCE:**
> - Dev notes and learnings from previous story
> - Review feedback and corrections needed
> - Files that were created/modified and their patterns
> - Testing approaches that worked/didn't work
> - Problems encountered and solutions found

**Implementation readiness coverage validation** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-03-epic-coverage-validation.md, lines 82-87):
> Using the PRD FR list from step 2:
> - Check each PRD FR against epic coverage
> - Identify FRs NOT covered in epics
> - Note any FRs in epics but NOT in PRD

**Project context as constitution** (docs/reference/workflow-map.md, lines 81-82):
> Create `project-context.md` to ensure AI agents follow your project's rules and preferences. This file works like a constitution for your project -- it guides implementation decisions across all workflows.

## Pattern Description

BMAD implements a cascade of artifacts where each phase's output becomes the constraining context for the next phase's input. The chain flows:

```
Product Brief/PRFAQ -> PRD -> Architecture -> Epics/Stories -> Story Files -> Code
                               UX Design ->
```

At each stage, the upstream artifacts are loaded and their decisions propagated downstream:
- The PRD's functional requirements constrain what the architecture must support
- The architecture's technical decisions constrain how epics and stories are decomposed
- The stories' acceptance criteria constrain what the developer implements
- The project-context.md serves as a cross-cutting "constitution" loaded at every stage

The create-story workflow is the most aggressive consumer: it loads ALL upstream artifacts (PRD, architecture, UX, epics) and extracts relevant information into a comprehensive "developer guardrails" section. It also loads the previous story's results for continuity.

## Underlying Theory

LLM agents operating in isolation make locally reasonable but globally inconsistent decisions. Without architecture context, two developer agents might choose different ORM libraries. Without PRD context, an architect might make assumptions about requirements. The artifact cascade ensures that decisions made in earlier phases are explicitly available as constraints in later phases.

The "without this structure, agents make inconsistent decisions" statement in the workflow map is a direct assertion of the theory: context engineering is the primary mechanism for ensuring consistency across independently operating agents.

## Mechanism

### Structure
- Phase 1 artifacts: product brief, PRFAQ, research documents
- Phase 2 artifacts: PRD, UX spec
- Phase 3 artifacts: architecture, epics/stories, implementation readiness report
- Phase 4 artifacts: sprint-status.yaml, story files, code, review results
- Cross-cutting: project-context.md (loaded at every phase)
- Inter-story: previous story intelligence feeds into next story creation

### Enforcement
- Implementation readiness check validates artifact alignment before phase 4
- Create-story exhaustive analysis requires loading ALL upstream artifacts
- FR coverage matrix ensures every requirement has an implementation path
- Architecture extraction creates explicit "developer guardrails" in story files
- Previous story intelligence prevents repeating mistakes

### Variations
- **Full cascade**: All artifacts from all phases loaded progressively
- **Create-story compression**: All upstream artifacts distilled into a single story file
- **Quick-dev bypass**: Quick Flow skips the cascade, using direct intent + project context
- **Selective loading**: Architecture and UX loaded selectively (relevant sections only)
- **Sharded document support**: All artifacts support both whole-file and sharded-directory formats

## Cross-References

### Relies On Assumptions
- Agents operating in isolation make globally inconsistent decisions
- Context engineering is the primary mechanism for inter-agent consistency
- Each phase's decisions genuinely constrain subsequent phases
- Previous story learnings are valuable for subsequent story implementation

### Protected By Interceptions
- Implementation readiness gate validates cross-artifact alignment
- FR coverage matrix catches requirements that fell through the cracks
- Create-story exhaustive analysis prevents lazy artifact loading
- Duplicate document detection prevents using wrong artifact versions

### Composes With Patterns
- Four-phase lifecycle pipeline (cascade follows the phase structure)
- Read-before-write (upstream artifacts must be loaded before downstream action)
- Context window pressure management (selective loading and compression)
- Review gates (readiness check validates cascade integrity)

### Instances Across Frameworks
- **Superpowers**: pipeline-with-hard-gates propagates context between phases but without formal artifact types or coverage validation
- **Get-Shit-Done**: two-step-context-assembly loads plan + codebase context but does not have a multi-phase artifact cascade
- BMAD's artifact cascade with coverage validation, sharded document support, and previous-story intelligence is the most elaborate context propagation mechanism observed across all frameworks
