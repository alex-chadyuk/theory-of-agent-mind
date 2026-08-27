# Pattern: Deferred Work Tracking

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: organizational
- **Pattern Type**: knowledge-accumulation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md
- **Lines**: 43-44
- **Quote**:
> - **defer** -- pre-existing issue not caused by this story, surfaced incidentally by the review. Collect for later focused attention.
> [...]
> - **defer** -- Append to `{deferred_work_file}`.

### Additional Occurrences

**Quick-dev step-01 multi-goal split** (src/bmm-skills/4-implementation/bmad-quick-dev/step-01-clarify-and-route.md, lines 50-51):
> - On **S**: Append deferred goals to `{deferred_work_file}`. Narrow scope to the first-mentioned goal. Continue routing.

**Quick-dev step-02 token split** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 22):
> - On **S**: Propose the split -- name each secondary goal. Append deferred goals to `{deferred_work_file}`.

**One-shot defer** (src/bmm-skills/4-implementation/bmad-quick-dev/step-oneshot.md, lines 28):
> - **defer** -- pre-existing issue not caused by this change. Append to `{deferred_work_file}`.

**Code review defer** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-04-present.md, lines 30-32):
> Also append each `defer` finding to `{deferred_work_file}` under a heading `## Deferred from: code review ({date})`. If `{spec_file}` is set, include its basename in the heading (e.g., `code review of story-3.3 (2026-03-18)`). One bullet per finding with description.

**Code review triage classification** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-03-triage.md, lines 36):
> - **defer** -- Pre-existing issue not caused by the current change. Real but not actionable now.

## Pattern Description

BMAD maintains a persistent `deferred-work.md` file that accumulates work items that are real but not actionable in the current context. Work gets deferred from three sources:

1. **Scope splitting**: When a spec has multiple goals or exceeds the 1600-token budget, secondary goals are deferred rather than discarded
2. **Review findings**: Pre-existing issues surfaced during code review that are not caused by the current change
3. **Triage classification**: Review findings classified as "real but not actionable now"

Each deferred item is appended with its source context (which review or split produced it, the date, and a description). This creates a growing backlog of known issues and future work that is never lost.

The distinction between "defer" and "reject" in review triage is important: deferred items are real issues that deserve future attention, while rejected items are noise. Only genuinely real issues get deferred -- "when unsure between defer and reject, prefer reject" (quick-dev) vs. "when unsure between defer and reject, prefer reject -- only defer findings you are confident are real" (code review triage).

## Underlying Theory

Agents working on focused tasks frequently discover issues beyond their current scope. Without a mechanism to capture these discoveries, they face two bad options: scope-creep (fix it now, risking the current task) or forgetting (ignore it, losing the insight). The deferred work file provides a third option: acknowledge the issue, record it with context, and continue with the current task.

This mirrors the agile concept of a "parking lot" or "technical debt register" -- a place for legitimate concerns that should not derail the current sprint.

## Mechanism

### Structure
- `{implementation_artifacts}/deferred-work.md` as persistent accumulation file
- Deferred items have: source heading (review/split origin), date, description
- Items accumulated from: scope splits, review triage, code review findings
- File grows over time, never shrinks automatically

### Enforcement
- "Append to `{deferred_work_file}`" directive in multiple workflows
- Source context headers (e.g., `## Deferred from: code review of story-3.3 (2026-03-18)`)
- "Only defer findings you are confident are real" prevents noise accumulation
- Deferred items in story files marked as `[x] [Review][Defer]` with explanation

### Variations
- **Scope splits**: Deferred goals from multi-goal detection and token budget exceedance
- **Quick-dev review**: Deferred pre-existing issues during review
- **Code review**: Deferred findings with source context and date headers
- **One-shot**: Lightweight defer for zero-blast-radius changes

## Cross-References

### Relies On Assumptions
- Agents frequently discover issues beyond their current scope
- Scope-creep and forgetting are both unacceptable responses to out-of-scope issues
- Accumulated deferred work creates a valuable future backlog
- Source context helps prioritize deferred items later

### Protected By Interceptions
- "Only defer findings you are confident are real" prevents noise accumulation
- Append-only file prevents accidental deletion of deferred items
- Source context headers prevent deferred items from becoming orphaned

### Composes With Patterns
- Context window pressure management (scope splitting defers to keep specs within budget)
- Spec revision loop (deferred items survive review loopbacks)
- Parallel review layers (review findings feed into defer classification)
- Sprint status state machine (deferred work could feed future sprint planning)

### Instances Across Frameworks
- **Superpowers**: No explicit deferred work tracking mechanism
- **Get-Shit-Done**: No explicit deferred work file; uses plan-check-replan for scope management
- BMAD's persistent deferred-work.md with source-context headers is unique across all analyzed frameworks
