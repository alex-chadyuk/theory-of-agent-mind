# Assumption: Spec-Driven Development Outperforms Ad-Hoc Coding

## Metadata
- **Framework**: get-shit-done
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 25-28
- **Quote**:
> Spec-driven development — Requirements → research → plans → execution → verification pipeline

### Supporting Evidence
- **File**: README.md — "Spec-driven development workflow: Questions → Research → Requirements → Roadmap → Plan → Execute → Verify → Ship"
- **File**: get-shit-done/references/questioning.md, lines 15-26 — Downstream phases (research, requirements, roadmap, plan-phase, execute-phase) all depend on clear specifications from earlier phases. "A vague PROJECT.md forces every downstream phase to guess. The cost compounds."

## The Assumption

GSD assumes that producing detailed specifications before coding is fundamentally better than ad-hoc development. The full pipeline (questioning → research → requirements → roadmap → discuss → plan → execute → verify → ship) is the framework's primary workflow. Even the "quick" mode produces a plan before execution. Only `/gsd:fast` allows direct coding, and it's explicitly scoped to "trivial tasks" (typos, config, imports). This reflects a belief that specification prevents rework, catches misunderstandings early, and produces higher-quality output.

## Why This Is an Assumption

Agile and lean methodologies argue that for many tasks, building quickly and iterating is faster than specifying completely upfront. Some developers prefer to "spike" — build a rough prototype, learn from it, then formalize. TDD advocates argue that tests ARE the specification. GSD's heavy specification overhead (questioning → research → requirements → roadmap → discuss → plan) may be counterproductive for small features, experimental work, or domains where requirements emerge through building.

## Implications

Every feature goes through a multi-phase pipeline even when the developer knows exactly what to build. The framework produces substantial documentation (.planning/ directory with PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, CONTEXT.md, PLAN.md, SUMMARY.md, VERIFICATION.md per phase). This creates an audit trail but also overhead. The `quick` and `fast` modes exist as escape valves, suggesting the authors recognize the full pipeline isn't always appropriate.

## Dependencies and Conflicts

### Depends On
- Users are willing to invest time in specification before coding
- The specification process adds value beyond what the user already knows
- Plan quality is high enough that execution closely follows plans

### Conflicts With
- Lean/agile "build to learn" philosophies
- Rapid prototyping workflows
- Small-change workflows where specification overhead exceeds implementation time

### Related Patterns
- Pipeline with gates (the organizational structure enforcing spec-driven flow)
- Dream extraction questioning (the specification entry point)
- Plan-check-replan loop (quality gate on specifications)

### Related Interceptions
- Checkpoint gates (enforce pause points in the pipeline)
- Must-haves system (make specifications verifiable)
