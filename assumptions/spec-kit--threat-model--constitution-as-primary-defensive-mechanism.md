# Assumption: The Constitution Check Is Sufficient as the Primary Defense Against Architectural Drift

## Metadata
- **Framework**: spec-kit
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/analyze.md
- **Lines**: 23-25
- **Quote**:
> **Constitution Authority**: The project constitution (`/memory/constitution.md`) is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL and require adjustment of the spec, plan, or tasks -- not dilution, reinterpretation, or silent ignoring of the principle.

### Supporting Evidence
- **File**: templates/commands/plan.md, lines 67-70 — "Load context: Read FEATURE_SPEC and `/memory/constitution.md` / Fill Constitution Check section from constitution / Evaluate gates (ERROR if violations unjustified)"
- **File**: templates/plan-template.md, lines 30-34 — "## Constitution Check / *GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*"
- **File**: spec-driven.md, lines 206-224 — Phase -1 gates enforce constitutional principles: "Simplicity Gate (Article VII)", "Anti-Abstraction Gate (Article VIII)", "Integration-First Gate (Article IX)" with checkboxes the agent must evaluate.
- **File**: templates/plan-template.md, lines 97-103 — "## Complexity Tracking / Fill ONLY if Constitution Check has violations that must be justified" — violations require explicit justification with documented rationale.

## The Assumption

Spec Kit assumes that a project constitution, enforced through template-embedded gates and analysis command authority, is a sufficient defense against architectural drift, scope creep, over-engineering, and principle violations. The constitution check appears at two points: (1) as a gate in the plan command (before research and after design), and (2) as a CRITICAL-severity check in the analyze command. This is the framework's strongest defensive mechanism — there is no equivalent for other types of drift (quality degradation, specification drift, testing gaps).

## Why This Is an Assumption

Constitution checks depend on: (1) the constitution containing meaningful, testable principles, (2) the LLM correctly evaluating compliance against those principles, (3) the LLM honestly reporting violations rather than rationalizing compliance, and (4) the user maintaining the constitution over time. If any of these fail, the defense mechanism is hollow. An LLM might rationalize that a complex abstraction "aligns with simplicity principles" by reinterpreting "simplicity." A framework with stronger defenses might use automated static analysis, external reviewers, or multiple independent evaluations rather than relying on the same LLM to both generate and evaluate architectural decisions.

## Implications

The constitution-as-defense pattern puts significant weight on the quality of the initial constitution and the LLM's ability to honestly self-evaluate. This is a form of "fox guarding the henhouse" — the same agent that produces the plan also evaluates whether the plan violates constitutional principles. The Complexity Tracking section provides some mitigation (violations must be explicitly documented), but the documentation itself is produced by the same potentially self-rationalizing agent. The analyze command provides a second evaluation pass, but it too relies on the agent's ability to detect constitution violations.

## Dependencies and Conflicts

### Depends On
- Constitution contains specific, testable principles (not vague aspirations)
- LLMs can accurately evaluate their own output against governance principles
- LLMs will honestly report violations rather than rationalize compliance
- Users maintain the constitution and review violation justifications

### Conflicts With
- superpowers' external-reviewer pattern (separate subagent reviews compliance)
- Automated enforcement via static analysis tools
- Multi-perspective evaluation (different agents evaluate from different angles)

### Related Patterns
- Constitution-as-gate pattern (must pass before proceeding)
- Self-evaluation pattern (same agent evaluates its own compliance)
- Justified-violation pattern (violations documented with rationale)
- Non-negotiable authority pattern (constitution conflicts are CRITICAL)

### Related Interceptions
- Plan command's constitution check gate (ERROR on unjustified violations)
- Analyze command's constitution authority (non-negotiable, CRITICAL severity)
- Complexity Tracking section for documenting justified violations
