# Assumption: Planning Is 95% of the Work — Upstream Spec Quality Determines Outcomes

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 34
- **Quote**:
> - **Quality Over Speed**: Planning is 95% of the work

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 14-15 — "**Development Philosophy:** 'Planning is 95% of the work. Tests are 95% of planning. Write tests first, implement second, validate always.'"
- **File**: prd-taskmaster/reference/taskmaster-integration-guide.md, Lines 32-37 — "Why This Matters: 'Planning is 95% of the work with vibe coding' / A vague PRD generates vague tasks → Poor implementation / A detailed PRD generates specific tasks → Successful implementation".
- **File**: prd-taskmaster/README.md, Lines 471-474 — "Planning is 95% of the work. A comprehensive, validated PRD is the foundation of successful implementation."
- **File**: prd-taskmaster/SKILL.md.pre-codify, Line 39 — "**Quality Over Speed**: Planning is 95% of the work. Take time to create comprehensive PRDs that enable successful implementation."

## The Assumption

PRD-Taskmaster's central thesis is that ~95% of the value of a software-development engagement is determined upstream — by the quality of the PRD — and that the implementation phase is downstream mechanics that proceed correctly if the spec is correct. The framework's heavy investment in PRD quality (12-section template, 13 validation checks, vague-language regex, discovery interview, smart defaults, manual review checklist) is justified by this belief. The slogan is repeated in three different files and serves as the framework's animating principle.

## Why This Is an Assumption

This is a contestable theory of where software-development value is created. Frameworks like superpowers (continuous evolution of design-during-implementation) or get-shit-done (implementation IS the spec) hold the opposite view: that planning is small and execution is the long pole. PRD-Taskmaster commits all the way to the spec-first position. The "95%" is a rhetorical anchor (not derived from data) but the framework's design IS calibrated to act on it — task-execution is explicitly relegated to "mechanics" in `SKILL.md:21` and CLAUDE.md.template's TDD cycle.

## Implications

- The entire upstream pipeline (Steps 1-7) is dedicated to PRD construction; the "execution mode" choice (Step 11) is presented as optional / handoff-able.
- Failures during execution are attributed back to spec quality ("if tasks are vague, trace back to PRD" — validation-checklist.md:387-389) rather than to executor capability.
- The framework's "Taskmaster Required" hard gate enforces that even task BREAKDOWN happens via a separate planning-grade tool, not via the executing agent's improvisation.
- The implication propagates recursively: "Planning is 95% of the work" → "Tests are 95% of planning" → tests-first must be enforced even within the implementation phase. The fractal-planning structure shows up in the CLAUDE.md.template's TDD primacy.
- Effort estimation is upstream-loaded: 30+ hours of planning effort is implicit in the 12-section template's 130-hour worked example.

## Dependencies and Conflicts

### Depends On
- LLMs reliably translate detailed specs into faithful implementations.
- Spec defects propagate into implementation defects (causal chain).
- The user has time/incentive to invest heavily upstream.
- Specs do not need significant revision during implementation (a strong claim).

### Conflicts With
- Iterative-discovery frameworks (superpowers, OpenSpec at the "fluid-not-rigid" end).
- Vibe-coding / TDD-first frameworks where the spec emerges from tests.
- Agile principles where "responding to change over following a plan" is foundational.

### Related Patterns
- Pipeline (Discovery → PRD → Validate → Tasks → Execute) as `organizational/pipeline`.
- Artifact-cascade (PRD → Tasks → Subtasks → Code) as `organizational/artifact-cascade`.
- Pre-PRD discovery as `cognitive/decomposition`.
- Validation-driven gating as `economic/effort-allocation` (effort goes upstream).

### Related Interceptions
- The vague-language regex (script.py:101-105) is the operational mechanism — it catches the moment where spec quality could degrade.
- "If grade is NEEDS_WORK, strongly recommend fixing before proceeding" (SKILL.md:164) — gate-strength interception.

### Theory Linkage
- **specification-theory** (formal-translation, far end): the framework places its bet at the formal-spec extreme of the spectrum.
- **quality-theory** (process-correct, with spec-quality as the dominant process): "good" is defined by upstream artifact compliance.
- **error-theory** (architectural, content-shaped): failures are attributed to content properties (vagueness, missing fields), not to LLM-psychological lapses.
