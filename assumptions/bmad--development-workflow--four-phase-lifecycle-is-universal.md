# Assumption: A Four-Phase Lifecycle (Analysis-Planning-Solutioning-Implementation) Is Universally Applicable

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/module.yaml
- **Lines**: 1-4
- **Quote**:
> code: bmm
> name: "BMad Method Agile-AI Driven-Development"
> description: "AI-driven agile development framework"

### Supporting Evidence
- **File**: docs/explanation/why-solutioning-matters.md, Lines 9
> Phase 3 (Solutioning) translates **what** to build (from Planning) into **how** to build it (technical design). This phase prevents agent conflicts in multi-epic projects by documenting architectural decisions before implementation begins.

- **File**: docs/explanation/why-solutioning-matters.md, Lines 55-61
> | Quick Flow | No - skip entirely |
> | BMad Method Simple | Optional |
> | BMad Method Complex | Yes |
> | Enterprise | Yes |

- **File**: src/core-skills/bmad-help/SKILL.md, Lines 38-40
> **Phases** determine the high-level flow:
> - `anytime` -- available regardless of workflow state
> - Numbered phases (`1-analysis`, `2-planning`, etc.) flow in order

- The four phases are encoded in the directory structure: `src/bmm-skills/1-analysis/`, `2-plan-workflows/`, `3-solutioning/`, `4-implementation/`

## The Assumption

BMAD assumes that software development follows a four-phase lifecycle: (1) Analysis (research, product brief, documentation), (2) Planning (PRD, UX design), (3) Solutioning (architecture, epics/stories), and (4) Implementation (sprint planning, development, code review, retrospective). While BMAD acknowledges that phases can be optional (solutioning is "No" for Quick Flow, "Optional" for simple projects), the framework is architecturally organized around this progression. The phase structure is embedded in directory names, skill ordering, and the help system's navigation logic.

## Why This Is an Assumption

Many development methodologies do not follow this specific four-phase model. Agile/XP emphasizes continuous iteration without distinct phases. Lean Startup uses build-measure-learn cycles that may skip formal analysis and solutioning entirely. Spike-and-iterate approaches start with implementation to discover requirements. The assumption that analysis must precede planning, which must precede solutioning, which must precede implementation, embeds a waterfall-like sequencing within an agile framework. BMAD mitigates this with Quick Flow as an escape valve for simple projects, but the core architecture assumes the full lifecycle.

## Implications

The phase structure creates a dependency chain: agents in Phase 4 expect artifacts from Phase 3 (architecture, epics), which expects artifacts from Phase 2 (PRD), which expects artifacts from Phase 1 (product brief). The implementation readiness check validates that all upstream artifacts exist and are aligned before implementation begins. This creates a quality gate system that assumes sequential artifact production. Quick Flow exists as an alternative for projects where this lifecycle is overkill, suggesting the framework recognizes the assumption's limitations.

## Dependencies and Conflicts

### Depends On
- Projects benefit from sequential phase progression
- Artifacts from early phases meaningfully improve later-phase quality
- The four phases cover the necessary concerns for software development

### Conflicts With
- Pure agile/XP continuous iteration models
- Lean Startup build-measure-learn cycles
- Spike-driven development that starts with implementation

### Related Patterns
- Directory structure encoding phase progression
- Phase-based skill categorization in help system
- Artifact dependency chain across phases
- Quick Flow as phase-bypass escape valve

### Related Interceptions
- Implementation readiness check as Phase 3-to-4 gate
- PRD validation as Phase 2 quality gate

### Theory Linkage
- Sequential artifact production improves downstream quality
- Multi-agent coordination requires explicit shared artifacts
