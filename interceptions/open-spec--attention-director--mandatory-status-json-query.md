# Interception: Mandatory `openspec status --json` Query (Workflow Orientation)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: attention-director
- **Target Failure Mode**: Stale-state action — the agent operates on assumed state without consulting the runtime authority, leading to actions on artifacts that have changed since the agent last reasoned about them
- **Delivery Mechanism**: prompt-text (every workflow skill begins with the same CLI invocation)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 33-41
- **Quote**:
> 2. **Check current status**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to understand current state. The response includes:
>    - `schemaName`: The workflow schema being used (e.g., "spec-driven")
>    - `artifacts`: Array of artifacts with their status ("done", "ready", "blocked")
>    - `isComplete`: Boolean indicating if all artifacts are complete

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 28-34
- **Quote**:
> 2. **Check status to understand the schema**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to understand:
>    - `schemaName`: The workflow being used (e.g., "spec-driven")
>    - Which artifact contains the tasks (typically "tasks" for spec-driven, check status for others)

- **File**: `src/core/templates/workflows/archive-change.ts`
- **Lines**: 28-35
- **Quote**:
> 2. **Check artifact completion status**
>
>    Run `openspec status --change "<name>" --json` to check artifact completion.
>
>    Parse the JSON to understand:
>    - `schemaName`: The workflow being used
>    - `artifacts`: List of artifacts with their status (`done` or other)

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 29-35
- **Quote**:
> 2. **Check status to understand the schema**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to understand:
>    - `schemaName`: The workflow being used (e.g., "spec-driven")
>    - Which artifacts exist for this change

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 43-50
- **Quote**:
> 3. **Get the artifact build order**
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to get:
>    - `applyRequires`: array of artifact IDs needed before implementation (e.g., `["tasks"]`)
>    - `artifacts`: list of all artifacts with their status and dependencies

The same pattern (status JSON query early in the step list, with field-by-field annotation) appears in `new-change.ts`, `ff-change.ts`, `bulk-archive-change.ts`, and `sync-specs.ts`. All 9 OPSX workflows that operate on a change include this query.

## The Interception

### Trigger
Always-on at workflow-skill invocation. Triggers as the *first action* (or near-first) of every workflow that operates on a change. The trigger is the workflow start itself, not a specific reasoning state — the framework forces orientation before reasoning.

### Redirect
Agent attention is redirected from "what do I remember about this change?" to "let me query the CLI for current state." The query produces a typed JSON response that the agent must parse, extracting `schemaName`, `artifacts[].status`, `isComplete`, `applyRequires`, etc.

The redirect is *attentional* in the sense that it forces the agent to *look* at the JSON before reasoning. Without the query step, the agent would proceed directly to action based on accumulated context.

### Mechanism
*Prompt-text procedural step* repeated near-verbatim across 9 skills × 2 surfaces. The pattern is:
1. *Numbered step* (typically step 2 or 3, after change selection).
2. *Bash code block* with the exact CLI invocation including `--json` flag.
3. *Field annotation list* enumerating the JSON keys the agent should extract.

The field annotations are an essential part of the mechanism: they prevent the agent from glancing at the JSON and missing important fields. The framework explicitly tells the agent *what to look at*, not just *to look*.

The companion structural mechanism: the CLI `openspec status --json` command in `src/commands/workflow/status.ts` always emits a complete typed response. The agent cannot get partial data; it gets the full state every time.

## Failure Mode Analysis

### What Goes Wrong Without This
Without a forced status query at workflow start, the agent's attention is *whatever it was on at the previous turn*. For a multi-turn session, this means:

1. *Stale assumptions persist*: agent's conviction that "we were working on add-auth, on the proposal, with these capabilities" persists across turns even if the user edited the proposal manually.
2. *Filesystem-state drift goes undetected*: a concurrent edit (user, another session, manual file move) doesn't enter the agent's reasoning.
3. *Schema swaps go unnoticed*: if the user's project default changed, the agent might still reason under the old schema.
4. *Dependency-graph progress is invisible*: completed artifacts elsewhere (a separate session) don't appear in the agent's mental model.

The mandatory query addresses all four by making the workflow's first action *attentional reset*.

A specific failure case: in a multi-day work session, the agent loaded the user's change context yesterday, the user edited `proposal.md` overnight, and today's session asks the agent to continue. Without status-first, the agent starts authoring the next artifact based on yesterday's proposal-as-it-was. With status-first (and dependency-file reads), the agent re-loads current state.

### How Common Is This Failure
The fact that this query pattern appears in *every* workflow skill (9 of 11) indicates it is universal to the framework's design. Stale-state action is treated as the dominant failure mode of agentic flows.

### Model Specificity
Universal but stronger in models with longer effective context windows — these models are *better* at maintaining old state, which makes the failure more pernicious.

## Layering

### Layer Depth
First-order attention director. Layered with `open-spec--priority-override--cli-json-as-source-of-truth` (which establishes the CLI as authoritative once it is consulted). The attention director gets the agent to *query*; the priority override governs *what it does with the answer*.

### Related Interceptions
- `open-spec--priority-override--cli-json-as-source-of-truth` — the authority claim
- `open-spec--attention-director--instructions-json-before-artifact` — the per-artifact attention director
- `open-spec--attention-director--apply-instructions-contextfiles-map` — the apply-time attention director
- `open-spec--thought--anti-fabrication-use-contextfiles` — adjacent rule preventing path fabrication

### Guards Pattern
Guards the *JSON-mediated context handoff* pattern (per Phase-1 framework report). The pattern depends on agents querying state before acting; this interception is the prompt-level enforcement of that.

### Based On Assumption
- Agents accumulate stale state in long sessions
- CLI queries are cheap (<10ms per the project-config.ts performance note)
- Status output is the canonical orientation surface — every key fact about a change is in the JSON
- Forcing a query at workflow start is more reliable than relying on the agent to self-prompt orientation

## Effectiveness

### Evidence of Effectiveness
- 9 skills × 2 surfaces = 18 instances of the same procedural step. Highest pattern repetition in the framework.
- Field-by-field annotations alongside each query (not just "run this command") indicate calibration against agents that ran the command but didn't parse the right fields.
- The `--json` flag is always present — the framework deliberately forces structured output, preventing agents from parsing free-form CLI output incorrectly.
- The query is positioned *before* any other action in the step list — sequencing is the mechanism's most explicit feature.

### Potential Weaknesses
- The agent can run the query and *misread* the JSON. Misreading is not detected.
- The agent could skip the query if it's confident about state from prior turns; the framework cannot enforce execution, only direct attention.
- Re-querying frequency varies across skills — `propose.ts` queries between every artifact; other skills query once at start. Mid-flight drift in those other skills is not caught.

### Comparable Approaches
- **Spec Kit**: `spec-kit--attention-director--prerequisite-script-execution.md` — closely analogous. Both frameworks force a CLI query before workflow logic.
- **BMAD**: `bmad--attention-director--read-complete-sprint-status-file.md` — different mechanism (read file vs. query CLI) but same anti-stale-state instinct.
- **Claude Code**: `claude-code--attention-director--memory-file-pre-flight-selection.md` — different domain (memory) but same pre-action consultation pattern.
