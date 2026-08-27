# Assumption: Markdown Checkboxes in `tasks.md` Are the Single Source of Truth for Implementation Progress

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: schemas/spec-driven/schema.yaml
- **Lines**: 113-145
- **Quote**:
> - id: tasks
>     generates: tasks.md
>     description: Implementation checklist with trackable tasks
>     template: tasks.md
>     instruction: |
>       Create the task list that breaks down the implementation work.
>
>       **IMPORTANT: Follow the template below exactly.** The apply phase parses
>       checkbox format to track progress. Tasks not using `- [ ]` won't be tracked.
>
>       Guidelines:
>       - Group related tasks under ## numbered headings
>       - Each task MUST be a checkbox: `- [ ] X.Y Task description`
>       - Tasks should be small enough to complete in one session
>       - Order tasks by dependency (what must be done first?)

### Supporting Evidence
- **File**: schemas/spec-driven/schema.yaml, lines 148-150 — apply phase: "apply: requires: [tasks] / tracks: tasks.md / instruction: | Read context files, work through pending tasks, mark complete as you go."
- **File**: src/core/templates/workflows/apply-change.ts, line 74 — "Mark task complete in the tasks file: `- [ ]` → `- [x]`".
- **File**: src/core/templates/workflows/apply-change.ts, line 148 — "Update task checkbox immediately after completing each task".
- **File**: src/core/templates/workflows/verify-change.ts, lines 56-63 — verify counts checkboxes: "If `contextFiles.tasks` exists, read every file path in it / Parse checkboxes: `- [ ]` (incomplete) vs `- [x]` (complete) / Count complete vs total tasks / If incomplete tasks exist: Add CRITICAL issue".
- **File**: src/core/templates/workflows/archive-change.ts, lines 41-50 — archive parses checkboxes for completion warning.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 44-46 — bulk archive parses checkboxes per change.
- **File**: src/core/utils/task-progress.ts (per Phase 1 framework report) — dedicated utility for checkbox-progress accounting.

## The Assumption

OpenSpec assumes a single literal markdown convention — `- [ ]` for incomplete and `- [x]` for complete — is the canonical representation of implementation progress. This convention is read by apply-change (to drive the loop), verify-change (to count completeness), archive-change (to warn on incompletion), bulk-archive-change (to summarize state), and the task-progress utility. There is no JSON state file, no per-task metadata, no "in-progress" or "blocked" states for tasks themselves — just two characters in a markdown file.

## Why This Is an Assumption

A framework with a different progress model would either: (a) maintain a separate JSON state file (`tasks.state.json` with `{task_id, status, completed_at, completed_by}`), (b) use a richer task description language (in-progress, blocked, skipped), or (c) integrate with an external task tracker (Linear, Jira). OpenSpec's choice — *human-editable* checkboxes as the only artifact — has the property that any user, any text editor, any AI agent, can read and update the state without specialized tools. It also has the property that *only* "to-do / done" is representable. The framework treats this binary as sufficient.

## Implications

(1) **Tasks must be small enough that "in-progress" doesn't matter.** The schema instruction explicitly says "Tasks should be small enough to complete in one session." If tasks were multi-session, the binary state would lose information. (2) **The user can edit tasks.md by hand.** A user who realizes a task is wrong can delete the line, add a new one, or mark it `[x]` themselves — the framework does not distinguish "agent completed" from "user completed". (3) **Verify's CRITICAL severity for incomplete tasks** (verify-change.ts:60-63) is the strongest claim verify makes — incomplete checkbox = CRITICAL — because the checkbox state is the most reliable signal in the system. (4) **The format is fragile.** Tasks not using `- [ ]` "won't be tracked" — agents that improvise (use `* [ ]` or `- ☐`) silently break the system. The schema instruction lampshades this in IMPORTANT prose. (5) **No notion of partial credit.** A task is done or not; there's no "60% implemented" state.

## Dependencies and Conflicts

### Depends On
- Agents reliably emit `- [ ]` and toggle to `- [x]` (recommended-tier models comply).
- Tasks are decomposed into one-session chunks (a workflow assumption).
- The user does not introduce variant checkbox styles that the parser misses.
- The checkbox-counting parser is robust to indentation, nesting, and edge cases (the validator backstops some).

### Conflicts With
- BMAD's per-step state files (`bmad--agent-capability--file-system-as-state-machine.md` is similar in spirit but BMAD distributes state across many files, not one).
- Frameworks with Kanban-style multi-state tasks (todo / doing / blocked / done).
- External-tracker-driven workflows (Linear's `/linear` integrations) where task state lives outside the repo.

### Related Patterns
- Single-source-of-truth pattern (one file, one representation)
- Human-and-agent-co-editable artifact (markdown is the lingua franca)
- Update-immediately-after-completion (apply-change.ts:148)

### Related Interceptions
- "**IMPORTANT: Follow the template below exactly.** The apply phase parses checkbox format to track progress. Tasks not using `- [ ]` won't be tracked." (`schemas/spec-driven/schema.yaml:120-121`) — anti-format-drift interception in the schema instruction.
- "Update task checkbox immediately after completing each task" (apply-change.ts:148) — anti-batch-update interception that protects against agents marking many tasks at once after the fact.

### Theory Linkage
- Strongly supports an Externalization Theory toward `prosthetic-cognition`: progress lives in markdown, not in agent memory.
- Reinforces a Quality Theory blend: `process-correct` for what counts as "task complete" (you literally toggled the checkbox), `outcome-correct` for whether the implementation actually works.
- Connects to a Compliance Theory toward `structure-based`: the format is enforced by the parser, not by persuasion.
