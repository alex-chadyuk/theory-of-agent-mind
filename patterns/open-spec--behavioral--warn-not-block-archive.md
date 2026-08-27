# Pattern: Warn-Not-Block Archive (Confirmable Soft Gate)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory (within archive skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/archive-change.ts`
- **Lines**: 36-52, 108-115
- **Quote**:
> **If any artifacts are not `done`:**
> - Display warning listing incomplete artifacts
> - Use **AskUserQuestion tool** to confirm user wants to proceed
> - Proceed if user confirms
>
> 3. **Check task completion status**
>
>    Read the tasks file (typically `tasks.md`) to check for incomplete tasks.
>
>    Count tasks marked with `- [ ]` (incomplete) vs `- [x]` (complete).
>
>    **If incomplete tasks found:**
>    - Display warning showing count of incomplete tasks
>    - Use **AskUserQuestion tool** to confirm user wants to proceed
>    - Proceed if user confirms
>
> …
>
> **Guardrails**
> - Always prompt for change selection if not provided
> - Use artifact graph (openspec status --json) for completion checking
> - Don't block archive on warnings - just inform and confirm
> - Preserve .openspec.yaml when moving to archive (it moves with the directory)
> - Show clear summary of what happened
> - If sync is requested, use openspec-sync-specs approach (agent-driven)

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/archive-change.ts:236-252` — output template "On Success With Warnings" explicitly accommodates warning-but-proceeded archives: "Archived with 2 incomplete artifacts / Archived with 3 incomplete tasks / Delta spec sync was skipped (user chose to skip)".
- `OpenSpec/src/core/templates/workflows/verify-change.ts:142-145` — verify is non-blocking too: "If CRITICAL issues: 'X critical issue(s) found. Fix before archiving.' / If only warnings: 'Ready for archive (with noted improvements).'" — verify *advises* archive but doesn't gate it.
- `OpenSpec/docs/workflows.md` references "Verify won't block archive, but it surfaces issues you might want to address first" (per framework report).
- `OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:107-118` — bulk archive uses a single confirmation for the whole batch with warnings shown for incomplete changes; "Allow any number of changes (1+ is fine, 2+ is the typical use case)".

## Pattern Description

OpenSpec's archive skills (`archive`, `bulk-archive`) implement a **confirmable soft gate** rather than a hard prerequisite check: when the change has incomplete artifacts, incomplete tasks, or unsynced delta specs, the archive does NOT fail. Instead, it:

1. **Detects** the incomplete state (parses status JSON + tasks.md).
2. **Displays** a warning enumerating what's incomplete.
3. **Confirms** with the user via AskUserQuestion ("proceed anyway?").
4. **Proceeds** if the user confirms — even with the warnings still active.
5. **Records** the warning state in the success-with-warnings output, so the archive's metadata makes its caveats explicit.

The explicit guardrail is **"Don't block archive on warnings - just inform and confirm"**.

This pattern intentionally inverts the conventional "build-fail" gate. Most CI systems treat incomplete tasks or failed verification as blocking errors. OpenSpec treats them as **information that requires user awareness but not user-blocking**.

## Underlying Theory

OpenSpec believes that overly-rigid archive gates produce real harm: changes get stuck in `openspec/changes/` for inability to flip a checkbox or finish a low-priority task, archive history loses fidelity (changes aren't archived when they should be), and the user develops bypass habits (manually editing files to mark them complete just to archive). All of these are worse than archiving with a recorded warning.

The pattern encodes three explicit theories:

1. **The user is the authority** — the framework cannot know whether an incomplete task is "must complete" or "abandoned task that's fine to leave open". The user does. The confirm step delegates the judgment.
2. **History is more valuable than purity** — archived-with-warnings is better than not-archived, because the archive serves as project memory. A lost archive is a lost decision record.
3. **Warnings are signal, not blockers** — by surfacing the warning in the success output ("Archived with 2 incomplete artifacts"), future readers see the state at archive time. The information isn't lost; it's logged.

The pattern composes with verify's non-blocking design. Verify produces CRITICAL findings, but archive doesn't read verify's report — they're parallel quality channels, not chained gates. This is OpenSpec's "fluid not rigid" stance enacted in the gate model: every quality check is advisory, not gating.

The bulk-archive variant extends the philosophy: the user can "Archive only N ready changes (skip incomplete)" or "Archive all N changes" — the framework offers options rather than blocking. The single-confirmation model treats the user as a competent judge of batch acceptability.

## Mechanism

### Structure
1. **Detect**:
   - `openspec status --change "<name>" --json` → check `artifacts[].status` for non-`done` items.
   - Read tasks.md → count `- [ ]` items.
   - Check `openspec/changes/<name>/specs/` → are there delta specs needing sync?
2. **Display warnings** for each non-clean condition with explicit counts.
3. **Confirm** via AskUserQuestion. Options vary by condition:
   - Incomplete artifacts: "Archive anyway / Cancel".
   - Incomplete tasks: "Archive anyway / Cancel".
   - Unsynced specs: "Sync now (recommended) / Archive without syncing / Cancel".
4. **Proceed** if user confirms.
5. **Record** warnings in the success output template.

### Enforcement
- **Prompt** — explicit conditional "If any artifacts are not `done`: Display warning… Use AskUserQuestion… Proceed if user confirms".
- **Guardrail** — verbatim "Don't block archive on warnings - just inform and confirm".
- **Output template** — "Output On Success With Warnings" template makes the warned-but-archived state a first-class outcome.
- **Sync delegation** — when user chooses sync, archive uses `Task` tool to invoke openspec-sync-specs; this is the same warn-not-block discipline (give user choice, don't force).

### Variations
- **Singleton archive** — sequential per-condition prompts (artifacts → tasks → sync).
- **Bulk archive** — single-confirmation with batch options ("Archive only N ready, skip incomplete" / "Archive all N").
- **No-warning case** — when everything is clean, archive proceeds without prompting (the soft gate disappears).
- **Hard error case** — archive *does* fail when target archive directory already exists (`archive-change.ts:78-80`); this is the only hard block in archive. The framework treats filesystem conflicts as different from progress conflicts.

## Cross-References

### Relies On Assumptions
- That users are competent to decide whether a warning is acceptable (vs. abdicating judgment to the framework).
- That archive history is sufficiently visible (in `openspec/changes/archive/YYYY-MM-DD-<name>/`) that warned-archives are reviewable later.
- That the cost of a wrong-archive is recoverable (the change folder still exists in the archive).

### Protected By Interceptions
- "Always prompt for change selection if not provided" — anti-auto-archive.
- "Show clear summary of what happened" — full audit trail in the success output.
- "Preserve .openspec.yaml when moving to archive" — the `.openspec.yaml` (with creation date and schema) survives, preserving provenance.

### Composes With Patterns
- `open-spec--behavioral--always-ask-selection` — selection is mandatory, even when proceeding.
- `open-spec--behavioral--tasks-checkbox-discipline` — the warning's precision depends on the checkbox grammar.
- `open-spec--cognitive--calibrated-severity-selection` — verify's non-blocking severity model is the same warn-not-block philosophy applied to a different surface.
- `open-spec--organizational--subagent-handoff-via-task-tool` — the sync-on-archive prompt uses the Task tool when user chooses sync.

### Instances Across Frameworks
- **Spec Kit**: prerequisite scripts (`--require-tasks`) are HARD gates — archive equivalents in Spec Kit would block. OpenSpec is more permissive.
- **BMAD**: HALT conditions (`bmad--cognitive--halt-condition-escalation`) — much more aggressive blocking; BMAD halts where OpenSpec only warns.
- **Claude Code**: ExitPlanMode requires explicit approval but it's a hard gate; once the plan is approved, execution proceeds without warn-confirm steps.
- The warn-not-block-with-confirmation model is OpenSpec-distinctive among analyzed frameworks. It reflects the framework's "fluid not rigid" stance applied to lifecycle transitions.

### Theory Linkage
Implements **autonomy-theory** at graduated-autonomy with user-as-judge for archive decisions. Also implements **quality-theory** at hybrid position — quality is advisory (the warning) but auditable (the success-with-warnings record). The framework's commitment to history-over-purity is implicit in this gate model.

## Economic Attributes
- **Cost Tier**: low — one or two AskUserQuestion calls when warnings exist; zero when clean.
- **When to Skip**: when the change is already clean (no warnings to confirm).
- **Tradeoff**: occasional warned-archives that slip through review in exchange for never blocking archive on overdue housekeeping. The framework's non-blocking verify is a parallel quality channel that catches genuine issues.
