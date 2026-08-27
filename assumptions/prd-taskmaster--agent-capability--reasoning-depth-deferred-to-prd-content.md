# Assumption: Multi-Step Reasoning Belongs in the PRD, Not in Per-Step Agent Reasoning

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 21-22, 34
- **Quote**:
> AI handles judgment (questions, content, decisions); script handles mechanics.
> ...
> - **Quality Over Speed**: Planning is 95% of the work

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 42-303 — the workflow is 12 numbered linear steps. There are no "if X is unclear, research" branches, no "if Y is risky, draft alternatives" forks, no "if Z is contested, run a debate" sub-flows.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 213-219 — Explore agent has thoroughness levels (`quick` / `medium` / `very thorough`) but only at execution time, not at PRD time.
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 821-855 — "Open Questions" and "Risks" sections invite the user to surface uncertainties, but these are ARTIFACTS produced; the PRD-Taskmaster workflow itself does not branch on them.
- **File**: prd-taskmaster/script.py, Lines 255-498 — the validator is structural, not semantic. It checks for SECTION presence, not for argument quality.

## The Assumption

PRD-Taskmaster front-loads multi-step reasoning into the PRD-construction phase: the LLM does its hard thinking once, in the discovery + write phase, and produces a comprehensive document. Downstream phases (validation, task generation, execution) are increasingly shallow — validation is regex, task generation is delegated to Taskmaster, execution is per-task with USER-TEST gates. The framework assumes deep reasoning happens UPSTREAM and that downstream steps are mechanical.

## Why This Is an Assumption

A framework that did not make this assumption would distribute reasoning more evenly: research before each task, debate alternatives at design points, escalate uncertainty mid-execution. PRD-Taskmaster's "Planning is 95% of the work" slogan IS the operational form of this assumption: 95% of reasoning is upstream, 5% is downstream mechanics. The framework even codifies the upstream/downstream split in `SKILL.md:21-22` ("AI handles judgment ... script handles mechanics").

## Implications

- The 12-step pipeline has no "loop back" branches — once past validation, the framework does not revisit PRD content even if execution surfaces new constraints.
- A novel architectural decision discovered mid-execution requires the user to halt, edit the PRD, and re-run validation — there's no in-flow refinement.
- The framework's "Open Questions" section is intended for upstream resolution before execution begins; if a question remains open at task time, the framework offers no guidance.
- Reasoning capacity is paid up-front (during the 5-15 minute discovery + PRD write); downstream tasks expect the LLM to merely *follow* the PRD, not to *reason* about it.
- This is consistent with the assumption that planning quality determines outcome — if planning is right, execution is mechanical.

## Dependencies and Conflicts

### Depends On
- The LLM can do enough reasoning during PRD construction to anticipate execution-time issues.
- The PRD doesn't need significant revision once execution starts.
- Downstream mechanical reasoning (test pass / blind-validator pass) is sufficient to catch issues.

### Conflicts With
- Iterative-discovery frameworks where reasoning is distributed throughout (superpowers).
- Spike-and-stabilize workflows where reasoning happens during exploration.
- Adaptive workflows that branch on intermediate findings.

### Related Patterns
- Pipeline (12 steps) as `organizational/pipeline`.
- AI-judgment / script-mechanics separation.
- Front-loaded discovery as `cognitive/decomposition` upfront.

### Related Interceptions
- The 13-check validator is the interception that catches reasoning-quality failures BEFORE downstream steps proceed.

### Theory Linkage
- **specification-theory** (formal-translation): all reasoning ends up encoded in the formal artifact (PRD); execution becomes interpretation.
- **quality-theory** (process-correct): downstream quality is a function of upstream artifact quality, not of downstream reasoning.
- **novelty-theory** (uniform-treatment): the framework does not vary reasoning depth by novelty — every PRD goes through the same 12-step process regardless of how routine or novel the work is.
