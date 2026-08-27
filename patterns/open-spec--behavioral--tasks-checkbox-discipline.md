# Pattern: Tasks.md Checkbox Discipline

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/apply-change.ts`
- **Lines**: 68-82, 142-150
- **Quote**:
> 6. **Implement tasks (loop until done or blocked)**
>
>    For each pending task:
>    - Show which task is being worked on
>    - Make the code changes required
>    - Keep changes minimal and focused
>    - Mark task complete in the tasks file: `- [ ]` → `- [x]`
>    - Continue to next task
>
>    **Pause if:**
>    - Task is unclear → ask for clarification
>    - Implementation reveals a design issue → suggest updating artifacts
>    - Error or blocker encountered → report and wait for guidance
>    - User interrupts
>
> …
>
> **Guardrails**
> - Keep going through tasks until done or blocked
> - …
> - Update task checkbox immediately after completing each task

### Additional Occurrences
- `OpenSpec/schemas/spec-driven/schema.yaml:117-146` (tasks instruction): "**IMPORTANT: Follow the template below exactly.** The apply phase parses checkbox format to track progress. Tasks not using `- [ ]` won't be tracked. … Each task MUST be a checkbox: `- [ ] X.Y Task description`".
- `OpenSpec/schemas/spec-driven/schema.yaml:148-154` (apply): "tracks: tasks.md / Read context files, work through pending tasks, mark complete as you go."
- `OpenSpec/src/core/templates/workflows/verify-change.ts:55-63` — Completeness check uses the same checkbox format as ground truth: "Parse checkboxes: `- [ ]` (incomplete) vs `- [x]` (complete)".
- `OpenSpec/src/core/templates/workflows/archive-change.ts:41-52` — archive checks tasks: "Read the tasks file (typically `tasks.md`) to check for incomplete tasks. Count tasks marked with `- [ ]` (incomplete) vs `- [x]` (complete)."
- `OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:42-46` — bulk archive does the same per-change task count.

## Pattern Description

OpenSpec's task tracking is grounded in a single mechanical rule: **the checkbox state in `tasks.md` is the only source of truth for implementation progress**. The agent must:

1. **Format tasks as `- [ ] N.M Task description`** at authoring time (`schema.yaml` mandates this; tasks not using `- [ ]` "won't be tracked").
2. **Walk tasks in order during apply** — pick a pending task, implement, mark `[x]`.
3. **Mark immediately on completion** — "Update task checkbox immediately after completing each task" — not in a deferred batch.
4. **Re-read tasks.md as authority** — verify, archive, and bulk-archive all parse the file directly to count complete vs incomplete tasks.

The checkbox is therefore **both a planning artifact and a state register**: the agent writes it as a plan during the tasks phase, and reads/edits it as state during apply/verify/archive. Multiple skills converge on the same `- [ ]`/`- [x]` grammar.

## Underlying Theory

OpenSpec believes implementation progress can be tracked reliably **without a separate state database** if and only if the source artifact (tasks.md) is treated as authoritative and the agent maintains it discipline. The single-source-of-truth model has three implications:

1. **No state drift** — there is no "agent's notion of progress" vs "what tasks.md says". The check after each task closes the loop tightly.
2. **Bisect-friendly history** — because tasks.md is a markdown file in version control, git history shows progress over commits. The framework benefits from this without building any custom tooling.
3. **Cross-skill compatibility** — verify, archive, bulk-archive can all reason about progress by parsing the same file, with no JSON state file to keep in sync.

The "immediately after completing" rule is calibrated against LLM tendency to defer marking ("I'll mark them all at the end"), which loses fidelity if the agent crashes mid-loop or the user interrupts. The mark must be atomic with the implementation: complete one task, mark it, only then move on.

The schema-level enforcement (`Tasks not using `- [ ]` won't be tracked`) is unusually direct — it tells the agent the consequence of grammar deviation without softening. This is OpenSpec's pattern of **silent-failure warnings**: the framework documents that violation produces a silent (non-error) outcome, putting the burden on the agent to comply.

## Mechanism

### Structure
1. **Authoring** (tasks artifact creation in continue/propose/ff/onboard):
   - Group related tasks under `## N <Heading>` headings.
   - Each task is `- [ ] N.M Task description`.
   - Order by dependency.
2. **Implementation** (apply skill):
   - Read tasks.md.
   - For each pending `- [ ]`: announce, implement, edit `- [ ]` → `- [x]`, continue.
3. **Verification** (verify skill):
   - Parse tasks.md.
   - Count `- [ ]` vs `- [x]`.
   - Each `- [ ]` is a CRITICAL Completeness issue.
4. **Archive** (archive/bulk-archive):
   - Parse tasks.md.
   - Warn if any `- [ ]` remain (warn-not-block).

### Enforcement
- **Schema instruction** — "**IMPORTANT: Follow the template below exactly.** The apply phase parses checkbox format to track progress."
- **Schema apply.tracks** — `tracks: tasks.md` declares the file the apply step monitors.
- **Apply guardrail** — "Update task checkbox immediately after completing each task".
- **Verify Completeness check** — "If incomplete tasks exist: Add CRITICAL issue for each incomplete task".
- **Archive warn check** — `archive-change.ts:47-52` proactively warns on incomplete tasks.

### Variations
- **Custom-schema variant** — different schemas can name a different file via `apply.tracks`. The skill's `apply-change.ts:32-34` reads `schemaName` and follows the appropriate file. The checkbox grammar is consistent across schemas.
- **Within-task progress** — the framework doesn't define sub-tasks; if the agent needs more granularity, it adds more `- [ ]` items at the same level.
- **Verify graceful degradation** — if `contextFiles.tasks` doesn't exist, the Completeness check skips task counting (`verify-change.ts:325-327`).
- **Bulk-archive variant** — counts per-change, displays in consolidated table.

## Cross-References

### Relies On Assumptions
- That LLMs can reliably edit a single line in a markdown file (`- [ ]` → `- [x]`) without corrupting surrounding content.
- That tasks are atomically completable — the binary checkbox doesn't model partial progress.
- That tasks are roughly uniform in size — the schema instruction recommends "Tasks should be small enough to complete in one session".

### Protected By Interceptions
- "Tasks not using `- [ ]` won't be tracked" — schema-level silent-failure warning.
- "Update task checkbox immediately" — anti-deferral guardrail.
- Pause-conditions enumeration (`open-spec--behavioral--pause-conditions-enumeration`) handles in-progress tasks that need clarification.

### Composes With Patterns
- `open-spec--organizational--filesystem-is-state` — tasks.md IS the progress state, no auxiliary store.
- `open-spec--behavioral--read-context-then-implement` — apply reads tasks.md as part of context.
- `open-spec--cognitive--three-dimension-audit-reasoning` — verify uses tasks.md as the Completeness signal.

### Instances Across Frameworks
- **BMAD**: dev-story uses `<step>` XML tags with state tracked in frontmatter (`stepsCompleted` array); OpenSpec uses inline checkboxes — markdown-native rather than XML-tracked.
- **Spec Kit**: tasks.md uses similar checkbox format; Spec Kit's tasks command produces a hierarchically numbered list with phase markers.
- **Claude Code**: TodoWrite is an in-context tool, not a persisted artifact; OpenSpec persists progress to disk.
- **Superpowers / GSD**: similar checkbox-based task lists; the convention is well-established across frameworks.

### Theory Linkage
Implements **externalization-theory** at `prosthetic-cognition` end — progress lives in the file, not in agent memory. Also implements **quality-theory** at `process-correct` end — every task is an explicit checkpoint that must be ticked before completion is claimed.

## Economic Attributes
- **Cost Tier**: low — checkbox edits are tiny diffs.
- **When to Skip**: not skippable; the convention is universal across the framework.
- **Tradeoff**: granular auditability at the cost of authoring discipline (tasks must be sized small enough for binary completion).
