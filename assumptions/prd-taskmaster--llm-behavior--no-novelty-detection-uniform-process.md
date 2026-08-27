# Assumption: All Work Is Routine — Same 12-Step Process Regardless of Novelty

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-absence
- **Strength**: background-assumption
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 42-256
- **Quote**:
> ## Workflow (12 Steps)
> ### Step 1: Preflight & Resume Detection
> ...
> ### Step 12: Summary & Start
> (no novelty branching, no research-depth scaling, no "if novel architecture, do X extra step", no "fast path" for routine cases)

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 89-115 — Discovery questions are a fixed 13. There is no Q14-25 reserved for "if this is novel, dig deeper", no Q1-5 fast path for "if this is routine, skip the rest".
- **File**: prd-taskmaster/SKILL.md, Lines 108 — Question 11: "Estimated complexity? (simple/typical/complex)" — the framework asks the user to self-classify but does NOT branch on the answer. The complexity label flows into the PRD as text but does not change the workflow.
- **File**: prd-taskmaster/script.py, Lines 501-512 — `cmd_calc_tasks` uses the same 1.5x formula regardless of complexity.
- **File**: prd-taskmaster/SKILL.md, Lines 132-138 — The two PRD templates (comprehensive vs minimal) are the framework's ONLY adaptive choice. There is no "research deeper", "draft alternatives", "do a spike first" branch.

## The Assumption

PRD-Taskmaster runs the same 12-step pipeline regardless of work novelty. The framework asks the user to self-classify as simple / typical / complex (Question 11), but uses that label only as PRD content — not as workflow branching. There is no novelty-detection mechanism, no research-depth scaling, no "fast path for routine work", and no "extended exploration for novel work". The two PRD templates (comprehensive / minimal) are the only adaptive lever, and that choice is offered upstream of discovery.

## Why This Is an Assumption

Frameworks like superpowers, BMAD, and Claude Code implement explicit novelty handling: research-depth dialing, persona-specific deep-dives, escalation paths for unfamiliar work. PRD-Taskmaster's silence on this is a position. The framework treats every PRD as if the user knows enough to fill the 12 sections, the LLM knows enough to expand from defaults, and the validator's structural checks are sufficient regardless of how new the territory is.

## Implications

- A user attempting a PRD for a novel architecture (e.g., a new ML system, a research prototype) gets the same template that targets web/API CRUD work. The defaults (PostgreSQL, Redis, JWT) bias AGAINST novelty.
- The 13 validation checks reward structural conformance to the comprehensive template's heading set; novel artifacts that need different sections are penalized.
- The 1.5x task-count formula doesn't account for higher uncertainty in novel work — a 10-requirement novel project gets 15 tasks, same as a 10-requirement boilerplate CRUD.
- The "Estimated complexity?" question is decorative — the framework does not modify any downstream behavior based on the answer.
- This makes the framework EFFICIENT for routine work but UNDER-FITTED for unusual work; users on novel projects must adapt the template manually.

## Dependencies and Conflicts

### Depends On
- Most users do routine web/API work where the 12-section template fits well.
- Users on novel projects can manually adapt the template without the framework's help.
- "Smart defaults" plus a comprehensive template covers enough variability that novelty handling is unnecessary.

### Conflicts With
- Frameworks with novelty-detection mechanisms (BMAD's persona-routing).
- Frameworks with research-depth dialing (superpowers' Explore agent thoroughness levels).
- Adaptive specifications (where unusual artifacts get unusual sections).

### Related Patterns
- Pipeline (12 steps) as `organizational/pipeline` — uniform shape.
- Comprehensive vs minimal template as `organizational/artifact-cascade` choice — the framework's only adaptive moment.

### Related Interceptions
- None — the absence of novelty-handling is itself the (non-)pattern.

### Theory Linkage
- **novelty-theory** (uniform-treatment, far end): the framework occupies the uniform-treatment extreme of the spectrum.
- **specification-theory** (formal-translation): the formal artifact is the same shape regardless of input variety.
- **economic / effort-allocation**: the framework allocates the same workflow effort to every PRD; novel work does not earn extra investigation.
