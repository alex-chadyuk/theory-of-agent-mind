# Pattern: Asymmetric Validation Rigor

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 1-5
- **Quote**:
> **Goal:** Validate that PRD, Architecture, Epics and Stories are complete and aligned before Phase 4 implementation starts, with a focus on ensuring epics and stories are logical and have accounted for all requirements and planning.
>
> **Your Role:** You are an expert Product Manager and Scrum Master, renowned and respected in the field of requirements traceability and spotting gaps in planning.

### Additional Occurrences
- src/bmm-skills/module-help.csv, line 23: Implementation readiness is `required=true` — mandatory before Phase 4.
- PRD validation has 13 step files (step-v-01 through step-v-13): format detection, parity check, density validation, brief coverage, measurability, traceability, implementation leakage, domain compliance, project type, SMART validation, holistic quality, completeness, and final report.
- src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-02-prd-analysis.md: Extracts every FR and NFR systematically — "FORBIDDEN to skip or summarize PRD content."
- src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-03-epic-coverage-validation.md, lines 88-99: Creates a complete FR-to-epic coverage matrix, documenting every gap.
- src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-05-epic-quality-review.md, lines 29-33: Role reinforcement — "Technical epics are wrong - find them. Forward dependencies are forbidden - catch them. Stories must be independently completable."
- src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-06-final-assessment.md, lines 67-70: Final assessment produces READY/NEEDS WORK/NOT READY decision.
- src/bmm-skills/module-help.csv: Phase 1 skills are all `required=false`. Phase 2: create-prd is `required=true`, create-ux is `required=false`. Phase 3: create-architecture, create-epics-and-stories, and check-implementation-readiness are all `required=true`. Phase 4: sprint-planning, create-story, and dev-story are `required=true`; code-review and retrospective are `required=false`.

## Pattern Description

BMAD allocates validation effort asymmetrically across its lifecycle. The framework concentrates its heaviest validation at two points: PRD validation (13 dedicated step files covering format, density, coverage, measurability, traceability, implementation leakage, domain compliance, project type, SMART criteria, holistic quality, and completeness) and implementation readiness (6 step files covering document discovery, PRD analysis, epic coverage validation, UX alignment, epic quality review, and final assessment). Meanwhile, Phase 1 (Analysis) is entirely optional, and within Phase 4, code review is `required=false`.

The required/optional distribution tells a clear story: the framework invests maximum rigor at the planning-to-implementation boundary (Phase 3 → Phase 4), moderate rigor in planning (Phase 2), and minimal mandatory rigor everywhere else. This creates an asymmetric funnel where errors must pass through increasingly rigorous validation gates as they approach implementation.

## Underlying Theory

Planning errors are cheaper to fix than implementation errors. A missing requirement caught during PRD validation costs a paragraph to add. The same missing requirement caught during implementation costs code rewriting, test updates, and potential architectural rework. By front-loading validation rigor at the planning-to-implementation boundary, the framework creates a "last chance" gate where defects are still cheap to fix.

The 13-step PRD validation reflects a belief that PRDs are the single highest-leverage artifact — every downstream document (architecture, epics, stories, implementation) derives from the PRD. A flawed PRD propagates errors multiplicatively. The implementation readiness check reflects a belief that the translation from planning artifacts to implementation stories is error-prone and requires explicit cross-reference validation.

## Mechanism

### Structure
Required/optional distribution across phases:
- **Phase 1 (Analysis)**: 0/6 required — entirely optional
- **Phase 2 (Planning)**: 1/2 required — PRD creation is mandatory, UX is optional
- **Phase 3 (Solutioning)**: 3/3 required — architecture, epics/stories, and readiness check are all mandatory
- **Phase 4 (Implementation)**: 3/7 required — sprint planning, story creation, and dev are mandatory; code review, QA, sprint status, and retrospective are optional

Validation depth at each gate:
- PRD validation: 13 steps (format, density, coverage, measurability, traceability, implementation leakage, domain compliance, project type, SMART, holistic quality, completeness, final report)
- Implementation readiness: 6 steps (document discovery, PRD analysis, epic coverage, UX alignment, epic quality, final assessment)
- Code review: 4 steps (gather context, review, triage, present) — but optional

### Enforcement
- Module-help.csv `required` field marks which workflows are mandatory in each phase
- Implementation readiness produces READY/NEEDS WORK/NOT READY gate decision
- PRD validation step rules: "FORBIDDEN to skip or summarize PRD content"
- Epic quality review: "Apply best practices without compromise"

### Variations
- **Full lifecycle**: All validation gates active (13-step PRD validation + 6-step readiness check + optional code review)
- **Quick Flow**: Bypasses Phases 1-3 entirely, replacing 19+ validation steps with a single-session plan-review cycle
- **Minimal path**: Skip Phase 1, create PRD (required), skip validation, create architecture and epics (required), run readiness check (required), implement

## Cross-References

### Relies On Assumptions
- Planning errors compound through downstream artifacts (cost amplification)
- PRDs are the highest-leverage artifact — errors propagate multiplicatively
- Planning-to-implementation translation is inherently error-prone
- Human judgment about when to run optional validations is reliable

### Protected By Interceptions
- Implementation readiness is a hard gate: READY/NEEDS WORK/NOT READY
- PRD validation step files enforce "FORBIDDEN to skip or summarize"
- Epic quality review enforces "Apply best practices without compromise"

### Composes With Patterns
- Optional analysis phase (the permissive front-end of the asymmetric funnel)
- Quick Flow bypass (collapses the asymmetric funnel into a single-session check)
- Three-layer adversarial review (the optional validation layer in Phase 4)

### Instances Across Frameworks
- **Superpowers**: Applies uniform rigor at every stage — no phase is optional, no gate is skippable. Superpowers' pipeline-with-hard-gates pattern treats every transition as equally important. This is a fundamentally different allocation strategy: Superpowers distributes validation evenly, BMAD concentrates it at the highest-leverage boundary.
- **Get-Shit-Done**: Uses the plan-check-replan loop to validate plans before execution, which is similar in spirit to BMAD's readiness check. However, GSD applies this loop at every plan boundary (every 2-3 tasks), while BMAD applies it once at the Phase 3→4 boundary. GSD also has mandatory discovery (research) where BMAD's analysis is optional — GSD front-loads rigor earlier.

### Theory Linkage
This pattern applies the Pareto principle to validation: 80% of defect-prevention value comes from 20% of validation investment, concentrated at the planning-to-implementation boundary. The framework's choice to make code review optional while making implementation readiness mandatory reveals a hierarchy of belief about where errors are most costly to miss.

## Economic Attributes
- **Cost Tier**: high (19+ validation steps across PRD validation and readiness check)
- **When to Skip**: Quick Flow bypasses all of this. Within the full lifecycle, PRD validation is a separate optional workflow (validate-prd) distinct from PRD creation — so users can create PRDs without the 13-step validation, though they lose the quality assurance.
- **Tradeoff**: Heavy pre-implementation validation consumes significant agent time (13 steps for PRD validation alone) but catches errors when they are cheapest to fix. Making Phase 4 code review optional while making Phase 3 readiness check mandatory reveals the framework's belief that planning defects are more expensive than implementation defects — a PRD missing a requirement is worse than code with a bug, because the code can be fixed but a missing requirement means the wrong thing was built.
