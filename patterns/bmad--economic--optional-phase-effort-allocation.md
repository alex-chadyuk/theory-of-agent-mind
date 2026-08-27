# Pattern: Optional Phase Effort Allocation

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/reference/workflow-map.md
- **Lines**: 22-23
- **Quote**:
> ## Phase 1: Analysis (Optional)
>
> Explore the problem space and validate ideas before committing to planning.

### Additional Occurrences

**Module help CSV required column** (src/bmm-skills/module-help.csv):
> bmad-brainstorming,BP,...,1-analysis,,,false,...
> bmad-product-brief,CB,...,1-analysis,,,false,...
> bmad-prfaq,WB,...,1-analysis,,,false,...
> bmad-create-prd,CP,...,2-planning,,,true,...
> bmad-create-architecture,CA,...,3-solutioning,,,true,...
> bmad-create-epics-and-stories,CE,...,3-solutioning,...,,true,...
> bmad-check-implementation-readiness,IR,...,3-solutioning,...,,true,...
> bmad-validate-prd,VP,...,2-planning,...,,false,...
> bmad-code-review,CR,...,4-implementation,...,,false,...
> bmad-retrospective,ER,...,4-implementation,...,,false,...

**Product brief vs PRFAQ alternatives** (src/bmm-skills/module-help.csv):
> bmad-product-brief,...,-A,1-analysis,,,false,...
> bmad-prfaq,...,-H,1-analysis,,,false,...

The `-A` and `-H` phase codes indicate these are alternative entry points into analysis, not sequential steps.

**Retrospective as optional** (src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, lines 93):
> 3. **Retrospective entry** - Key: `epic-{num}-retrospective`, Default status: `optional`

**UX design as conditional** (src/bmm-skills/module-help.csv):
> bmad-create-ux-design,...,2-planning,bmad-create-prd,,false,...

UX design follows PRD creation but is not required -- only recommended when UI is significant.

## Pattern Description

BMAD distinguishes between required and optional workflows within its lifecycle, creating a cost-quality spectrum where teams can invest effort proportional to project complexity:

**Required workflows** (must complete for standard lifecycle):
- Create PRD (phase 2)
- Create Architecture (phase 3)
- Create Epics and Stories (phase 3)
- Check Implementation Readiness (phase 3)
- Sprint Planning (phase 4)
- Create Story (phase 4)
- Dev Story (phase 4)

**Optional workflows** (recommended but skippable):
- All of Phase 1 (brainstorming, research, product brief, PRFAQ)
- PRD Validation (phase 2)
- UX Design (phase 2)
- Code Review (phase 4)
- Retrospective (phase 4)

Within Phase 1, product brief and PRFAQ are presented as alternatives (marked with `-A` and `-H` phase codes), not sequential steps. Teams choose one based on their needs: product brief for clear concepts, PRFAQ for concepts that need stress-testing.

## Underlying Theory

Not all projects need the same level of analysis, validation, and review. A greenfield product with uncertain market fit benefits enormously from PRFAQ and market research. A well-understood internal tool can skip directly to PRD creation. The optional/required distinction lets teams allocate effort where it adds the most value.

The retrospective being optional per-epic (default status: "optional") rather than mandatory acknowledges that retrospectives have diminishing returns -- they are most valuable when something went wrong or when patterns need to be captured, not after every epic.

## Mechanism

### Structure
- `required` column in module-help.csv marks mandatory vs. optional workflows
- Phase 1 entirely optional; Phase 2-4 have mix of required and optional
- Alternative workflows (product brief vs. PRFAQ) for the same phase
- Retrospective default status "optional" in sprint status
- UX design linked to PRD but not required

### Enforcement
- Required workflows must be completed before their dependencies can start
- `after` column in module-help.csv defines ordering constraints
- Implementation readiness check validates that required phase 2-3 artifacts exist
- Optional workflows can be skipped without blocking downstream workflows
- Help skill provides guidance on which optional workflows are most valuable

### Variations
- **Full investment**: All phases including Phase 1 research and all optional workflows
- **Standard lifecycle**: Skip Phase 1, complete all required workflows
- **Lean lifecycle**: Skip Phase 1, skip optional phase 2-4 workflows
- **Quick Flow**: Skip everything, go direct to implementation (emergency path)

## Cross-References

### Relies On Assumptions
- Project complexity varies and ceremony should match
- Phase 1 analysis has highest marginal value for uncertain projects
- Code review, while optional, significantly improves quality
- Retrospectives have diminishing returns and should be optional

### Protected By Interceptions
- Implementation readiness check catches skipping required workflows
- Help skill recommends optional workflows when relevant
- Module-help.csv `required` column makes the distinction explicit and visible

### Composes With Patterns
- Four-phase lifecycle pipeline (optional/required within the pipeline)
- Model tiering cost optimization (optional phases as cost lever)
- Review gate checkpoints (required gates protect critical transitions)
- Artifact cascade (optional artifacts enhance but are not required for cascade)

### Instances Across Frameworks
- **Superpowers**: No explicit optional/required distinction; all skills are implicitly optional
- **Get-Shit-Done**: Uses discovery levels (deep/normal/quick) rather than optional/required phases
- BMAD is unique in formally marking workflows as required or optional in a structured metadata system

## Economic Attributes
- **Cost Tier**: variable (low for minimal lifecycle, high for full lifecycle)
- **When to Skip**: Skip Phase 1 for well-understood projects; skip UX for backend-only projects; skip retrospective when no significant learnings; skip code review for low-risk changes (though not recommended)
- **Tradeoff**: Skipping optional workflows saves time/cost but increases risk of missed requirements (Phase 1), inconsistent UX (UX design), implementation errors (code review), and repeated mistakes (retrospective)
