# Pattern: Checkpoint Automation Boundaries

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 27-31
- **Quote**:
> ### CHECKPOINT 1
>
> Present summary. If token count exceeded 1600 and user chose [K], include the token count and explain why it may be a problem. HALT and ask human: `[A] Approve` | `[E] Edit`
>
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked -- only the human can change it.
> - **E**: Apply changes, then return to CHECKPOINT 1.

### Additional Occurrences

**Create-story zero intervention** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, line 12):
> - ZERO USER INTERVENTION: Process should be fully automated except for initial epic/story selection or missing documents

**Dev-story continuous execution** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 10-11):
> - Absolutely DO NOT stop because of "milestones", "significant progress", or "session boundaries". Continue in a single execution until the story is COMPLETE [...] UNLESS a HALT condition is triggered.

**Quick-dev step-01 multi-goal checkpoint** (src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 48-52):
> - HALT and ask human: `[S] Split -- pick first goal, defer the rest` | `[K] Keep all goals -- accept the risks`

**Code review checkpoint** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 55-57):
> ### CHECKPOINT
> Present a summary before proceeding: diff stats [...] HALT and wait for user confirmation to proceed.

**Implementation readiness step menus** (src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-01-document-discovery.md, lines 143-147):
> Display: **Select an Option:** [C] Continue to File Validation
> - ALWAYS halt and wait for user input after presenting menu
> - ONLY proceed with 'C' selection

**Code review patch handling** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-04-present.md, lines 54-55):
> **How would you like to handle the <Z> `patch` findings?**
> 0. **Batch-apply all** -- automatically fix every non-controversial patch (recommended when there are many)

## Pattern Description

BMAD draws explicit boundaries between automated execution (no human involvement) and human checkpoints (mandatory approval gates). The design principle is to maximize automation within phases while placing human checkpoints at phase boundaries and critical decision points:

**Fully automated** (no human intervention):
- Story creation from artifacts (create-story: "ZERO USER INTERVENTION")
- Story implementation (dev-story: continuous execution until HALT)
- Review subagent execution (parallel review layers run independently)
- Auto-fix of trivial patches (code review patch auto-fix)

**Human checkpoint required**:
- Spec approval before implementation (CHECKPOINT 1)
- Multi-goal scope decisions (split vs. keep)
- Token budget decisions (split vs. keep with risk acknowledgment)
- Review context confirmation before launching reviewers
- Decision-needed findings in code review
- Implementation readiness verdict (proceed vs. address issues)

The boundary is drawn at decision points where the agent cannot determine the correct choice without understanding the user's priorities, risk tolerance, or intent. Automated segments are those where the correct action can be derived from the spec, context, and rules alone.

## Underlying Theory

The optimal automation boundary sits where:
- Automated work is deterministic or derivable from available context
- Human work involves judgment about priorities, risk, or intent
- The cost of incorrect automated decisions exceeds the cost of asking the human

BMAD places checkpoints at "irreversible" or "high-cost-to-fix" transition points. Approving a spec before implementation is a checkpoint because implementation effort is wasted if the spec is wrong. But marking a task checkbox is automated because it can be verified against objective criteria (tests pass, AC satisfied).

The "batch-apply all" option for patches represents an interesting boundary case: it automates what would otherwise be N individual human decisions, but only for "non-controversial" patches, preserving human judgment for ambiguous cases.

## Mechanism

### Structure
- Fully automated segments: story creation, story implementation, review execution, patch auto-fix
- Human checkpoints: spec approval, scope decisions, budget decisions, context verification, decision-needed findings
- Decision routing: agent presents options, HALTs, waits for selection
- Batch automation: option to auto-apply non-controversial items

### Enforcement
- HALT at checkpoints with explicit option menus
- "ZERO USER INTERVENTION" for fully automated segments
- "DO NOT stop" for implementation (automation of execution)
- "HALT and ask human" for decisions (checkpoint at decision points)
- Decision-needed findings must be resolved before patches are handled

### Variations
- **Create-story**: Nearly fully automated (checkpoint only for missing documents)
- **Quick-dev**: Checkpoint at spec approval and scope/budget decisions
- **Dev-story**: Fully automated implementation with HALT only for exceptional conditions
- **Code review**: Human checkpoint for decision-needed findings, optional automation for patches
- **Implementation readiness**: Human checkpoint at each step via menus

## Cross-References

### Relies On Assumptions
- Some decisions are derivable from context; others require human judgment
- The cost of incorrect automation increases at phase boundaries
- Batch automation is acceptable for non-controversial items
- Continuous execution without pauses is better than unnecessary checkpoints

### Protected By Interceptions
- HALT instructions prevent automation past checkpoint boundaries
- "ZERO USER INTERVENTION" prevents unnecessary human interruption
- Continuous execution anti-pause prevents false checkpoints
- Decision-needed classification ensures ambiguous items reach humans

### Composes With Patterns
- Review gate checkpoints (checkpoints are the human-facing side of automation boundaries)
- Continuous execution anti-pause (enforces automation within segments)
- HALT condition escalation (HALTs define where automation yields to human)
- Spec revision loop (automates the revise cycle, checkpoints the approve/reject decision)

### Instances Across Frameworks
- **Get-Shit-Done**: checkpoint-pause-protocol defines similar boundaries but without batch automation or zero-intervention modes
- **Superpowers**: Uses human review gates but without explicit automation-segment labeling
- BMAD is unique in explicitly labeling segments as "ZERO USER INTERVENTION" alongside mandatory checkpoints, creating the clearest automation boundary specification across all analyzed frameworks

## Economic Attributes
- **Cost Tier**: medium (checkpoints add human time but automated segments reduce it)
- **When to Skip**: Consider fewer checkpoints for high-trust, well-defined work; consider more checkpoints for novel, high-risk, or ambiguous work
- **Tradeoff**: More checkpoints increase human time cost but reduce risk of costly automated errors; fewer checkpoints increase speed but risk incorrect autonomous decisions
