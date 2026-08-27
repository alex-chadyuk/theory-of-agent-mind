# Pattern: Sprint Status State Machine

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: behavioral
- **Pattern Type**: commit-discipline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md
- **Lines**: 225-256
- **Quote**:
> ### Status State Machine
>
> **Epic Status Flow:**
> ```
> backlog -> in-progress -> done
> ```
>
> **Story Status Flow:**
> ```
> backlog -> ready-for-dev -> in-progress -> review -> done
> ```
>
> **Retrospective Status:**
> ```
> optional <-> done
> ```

### Additional Occurrences

**Dev-story status update** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 228-240):
> <step n="4" goal="Mark story in-progress" tag="sprint-status">
>     [...]
>     <check if="current status == 'ready-for-dev' OR review_continuation == true">
>         <action>Update the story in the sprint status report to = "in-progress"</action>

**Dev-story completion status** (src/bmm-skills/4-implementation/bmad-dev-story/workflow.md, lines 362-367):
> <step n="9" goal="Story completion and mark for review" tag="sprint-status">
>     <action>Update the story Status to: "review"</action>

**Code review status sync** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-04-present.md, lines 89-109):
> - If all findings resolved AND no unresolved HIGH/MEDIUM issues remain: set `{new_status}` = `done`
> - If patch findings were left as action items: set `{new_status}` = `in-progress`

**Create-story status transitions** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, lines 341-342):
> <action>Set story Status to: "ready-for-dev"</action>

**Sprint status validation** (src/bmm-skills/4-implementation/bmad-sprint-status/workflow.md, lines 82-85):
> - Valid story statuses: backlog, ready-for-dev, in-progress, review, done, drafted (legacy)
> - Valid epic statuses: backlog, in-progress, done, contexted (legacy)
> - Valid retrospective statuses: optional, done

**Sprint planning preservation** (src/bmm-skills/4-implementation/bmad-sprint-planning/workflow.md, lines 114-116):
> **Preservation rule:**
> - If existing `{status_file}` exists and has more advanced status, preserve it
> - Never downgrade status (e.g., don't change `done` to `ready-for-dev`)

## Pattern Description

BMAD implements a formal state machine for tracking story, epic, and retrospective progress across the implementation lifecycle. Each workflow is responsible for transitioning stories to the appropriate state at the right time:

- `create-story`: backlog -> ready-for-dev
- `dev-story` start: ready-for-dev -> in-progress
- `dev-story` complete: in-progress -> review
- `code-review` approve: review -> done
- `code-review` changes needed: review -> in-progress (loop back)

The state machine has enforcement rules:
- **No downgrade**: Status can only move forward, never backward
- **Validation**: Unknown statuses trigger user correction prompts
- **Legacy compatibility**: Old status values (drafted, contexted) are mapped to current ones
- **Dual tracking**: Status is maintained in both the story file AND sprint-status.yaml
- **Sync verification**: Workflows verify expected previous state before transitioning

## Underlying Theory

Without a formal state machine, story status becomes ambiguous and agents make conflicting progress claims. The state machine creates a single source of truth that all agents reference, preventing scenarios where the dev agent marks a story done while the code review agent is still reviewing it.

The no-downgrade rule is particularly important: it prevents cascading status confusion where a re-run of sprint planning accidentally resets completed stories to backlog.

## Mechanism

### Structure
- sprint-status.yaml as the central tracking file
- Story status flow: backlog -> ready-for-dev -> in-progress -> review -> done
- Epic status flow: backlog -> in-progress -> done
- Each workflow responsible for specific transitions
- Dual tracking (story file + sprint-status.yaml) with sync

### Enforcement
- Never downgrade status rule prevents regression
- Unknown status validation with user correction prompt
- Status check before transition (verify expected previous state)
- File preservation during sprint planning re-runs
- `last_updated` timestamp for staleness detection (7-day warning)
- Orphan detection (stories without matching epics)
- Legacy status mapping for backward compatibility

### Variations
- **Forward transitions**: create-story, dev-story, code-review each own specific transitions
- **Backward loop**: code-review can send review -> in-progress when changes needed
- **Epic auto-transition**: First story creation auto-transitions epic from backlog to in-progress
- **Sprint status workflow**: Three execution modes (interactive, data, validate) for different use cases

## Cross-References

### Relies On Assumptions
- Without formal state tracking, agents make conflicting progress claims
- Status should only move forward (no accidental downgrades)
- Dual tracking (file + YAML) provides resilience against data loss
- Staleness detection prevents working from outdated status

### Protected By Interceptions
- No-downgrade rule prevents status regression
- Unknown status validation prevents invalid states
- Expected-state verification before transitions prevents race conditions
- 7-day staleness warning alerts to abandoned tracking

### Composes With Patterns
- Verify-before-claim (status transitions gated on verification)
- HALT condition escalation (invalid states trigger HALT or user correction)
- Artifact cascade (status transitions drive workflow routing)
- Read-before-write (sprint-status must be fully loaded before modification)

### Instances Across Frameworks
- **Get-Shit-Done**: No formal state machine; task status is implicit in plan structure
- **Superpowers**: pipeline-with-hard-gates defines phase transitions but not story-level state tracking
- BMAD's sprint-status state machine is unique in providing file-based persistent state tracking with validation, legacy compatibility, and dual-tracking across all analyzed frameworks
