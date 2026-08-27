# Pattern: Review Gate Checkpoints

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: review-gate
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md
- **Lines**: 1-5
- **Quote**:
> **Goal:** Validate that PRD, Architecture, Epics and Stories are complete and aligned before Phase 4 implementation starts, with a focus on ensuring epics and stories are logical and have accounted for all requirements and planning.

### Additional Occurrences

**Implementation readiness final assessment** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-06-final-assessment.md, lines 69-71):
> ### Overall Readiness Status
> [READY/NEEDS WORK/NOT READY]

**PRD validation** (src/bmm-skills/2-plan-workflows/bmad-validate-prd/workflow.md, lines 9-10):
> **Goal:** Validate existing PRDs against BMAD standards through comprehensive review.
> **Your Role:** Validation Architect and Quality Assurance Specialist.

**Quick-dev checkpoint** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 27-31):
> ### CHECKPOINT 1
> Present summary. [...] HALT and ask human: `[A] Approve` | `[E] Edit`
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked -- only the human can change it.
> - **E**: Apply changes, then return to CHECKPOINT 1.

**Code review present and act** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 55-57):
> ### CHECKPOINT
> Present a summary before proceeding: diff stats (files changed, lines added/removed), `{review_mode}`, and loaded spec/context docs (if any). HALT and wait for user confirmation to proceed.

**Create-story checklist** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, line 347):
> <action>Validate the newly created story file against `./checklist.md` and apply any required fixes before finalizing</action>

**Workflow step menus** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-01-document-discovery.md, lines 144-147):
> Display: **Select an Option:** [C] Continue to File Validation
> - ALWAYS halt and wait for user input after presenting menu
> - ONLY proceed with 'C' selection

## Pattern Description

BMAD places mandatory checkpoints at critical transition points in the workflow, creating gates that require either human approval or automated validation before proceeding. These gates exist at three scales:

1. **Phase transitions**: Implementation readiness check validates alignment across PRD, architecture, epics, and UX before phase 4 begins. Produces a READY/NEEDS WORK/NOT READY verdict.

2. **Workflow checkpoints**: Quick-dev has CHECKPOINT 1 at spec approval; code review has a checkpoint before launching review subagents. Each checkpoint presents a summary and halts for human confirmation.

3. **Step-level menus**: Within workflows, menu options ([C] Continue, [E] Edit, etc.) create human decision points. The agent must "ALWAYS halt and wait for user input" and "ONLY proceed with 'C' selection."

The pattern ensures that no major transition happens without human awareness and approval. This creates a "trust-but-verify" relationship where agents do the work but humans approve the transitions.

## Underlying Theory

Autonomous agents operating without checkpoints can propagate errors across phases. A flawed PRD leads to a flawed architecture leads to flawed stories leads to flawed implementation. Review gates catch errors at the boundaries between phases, where the cost of error correction is lowest.

The graduated gate rigidity reflects risk assessment: phase transitions get the heaviest gates (6-step implementation readiness review) while within-step transitions get lightweight menus ([C] Continue). This matches the principle that error cost increases with propagation distance.

## Mechanism

### Structure
- Phase 3->4 gate: Implementation readiness check (6 analysis steps, READY/NEEDS WORK/NOT READY)
- Spec approval gate: CHECKPOINT 1 with Approve/Edit options and frozen sections
- Review initiation gate: Context summary checkpoint before launching reviewers
- Step continuation gates: Menu-driven [C] Continue / other options at step boundaries
- Validation checklists: Automated checks before finalizing artifacts

### Enforcement
- "ALWAYS halt and wait for user input after presenting menu"
- "ONLY proceed with 'C' selection"
- CHECKPOINT labeled sections with explicit HALT
- READY/NEEDS WORK/NOT READY verdicts at phase transitions
- `<frozen-after-approval>` locks approved content
- Checklist validation before finalization

### Variations
- **Implementation readiness**: Heaviest gate -- 6-step multi-document analysis with final verdict
- **PRD validation**: Dedicated validation workflow against BMAD standards
- **Quick-dev checkpoint**: Binary Approve/Edit with frozen sections
- **Code review checkpoint**: Context summary verification before review
- **Step menus**: Lightweight [C]/[E] gates within workflows

## Cross-References

### Relies On Assumptions
- Error cost increases with propagation distance across phases
- Human judgment is required at phase transitions
- Automated validation catches systematic issues; human review catches contextual ones
- Lightweight gates within steps balance oversight with workflow velocity

### Protected By Interceptions
- Explicit HALT instructions prevent agents from auto-proceeding through gates
- Frozen sections prevent post-approval modification
- READY/NEEDS WORK/NOT READY forces a clear verdict

### Composes With Patterns
- Four-phase lifecycle pipeline (gates protect phase transitions)
- Artifact cascade (gates validate cascade integrity)
- HALT condition escalation (checkpoints are specialized HALT conditions)
- Append-only building (frozen sections prevent modification after approval)

### Instances Across Frameworks
- **Superpowers**: pipeline-with-hard-gates has phase-level gates but without graduated rigidity or multi-step validation workflows
- **Get-Shit-Done**: checkpoint-pause-protocol has explicit checkpoints but without phase-transition validation
- BMAD's graduated gate system (from lightweight menus to 6-step readiness reviews) is the most nuanced checkpoint hierarchy across all frameworks
