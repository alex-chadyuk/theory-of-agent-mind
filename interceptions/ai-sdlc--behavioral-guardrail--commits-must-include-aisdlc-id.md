# Interception: Commit Subjects Must Carry `(AISDLC-N)` for Auto-Move

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Lifecycle drift — task is implemented but the commit message omits the `(AISDLC-N)` reference, so the pre-push task-move hook cannot detect that the task is done, the task file stays in `backlog/tasks/`, and the PR merges without closing the backlog entry
- **Delivery Mechanism**: prompt-text (commit-message format in developer.md and CLAUDE.md) + structural detection in `check-task-moved.sh`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 162-172
- **Quote**:
> ## Commit message format
> ```
> <type>(<scope>): <imperative subject under 70 chars>
> ...
> ```
> `<type>` is one of: `feat`, `fix`, `test`, `docs`, `chore`, `style`, `refactor`. Reference the task ID at the end of the subject in parens: `feat: add docs sync (AISDLC-68)`.

- **File**: scripts/check-task-moved.sh
- **Lines**: 109-120
- **Quote**:
> # ── Step 4: scan commit subjects for (AISDLC-N) patterns ─────────────
> # git log range: REMOTE_SHA..LOCAL_SHA (commits that are in LOCAL but not yet
> # in REMOTE, i.e., the commits being pushed).
> TASK_IDS_RAW=$(
>   git log --format='%s' "${REMOTE_SHA}..${LOCAL_SHA}" 2>/dev/null \
>     | grep -oiE '\(AISDLC-[0-9]+(\.[0-9]+)?\)' \
>     ...
> )

## The Interception

### Trigger
A push that contains commits referencing one or more `(AISDLC-N)` patterns. The hook scans the push range, extracts task IDs, and decides whether to auto-move the task file.

### Redirect
If task IDs are present AND the task file is still in `backlog/tasks/`, the hook auto-invokes `cli-task-complete.mjs`, stages the move, commits as `chore: auto-close AISDLC-N (AISDLC-220)`, and exits 1 with "re-run git push." The redirect is structural: it provides the *correct* completion path.

### Mechanism
Two-layer:
1. **Prompt level**: developer.md and CLAUDE.md specify the commit-message format with `(AISDLC-N)` at end-of-subject.
2. **Structural level**: `check-task-moved.sh` scans push range, matches the pattern, invokes the cli helper. The match is case-insensitive (`grep -oiE`) and handles sub-task IDs (`AISDLC-68.2`).

The interception is the *combined* effect: the agent must follow the format AND the script must detect-and-act on the format.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent commits as `feat: add docs sync` (no task ID). Push succeeds. PR opens. PR merges. Backlog task file remains in `backlog/tasks/` — the lifecycle isn't closed. Operator must manually move the file or run `mcp__backlog__task_complete`. Frequency: every task.

### How Common Is This Failure
Standard LLM omission — task IDs are easy to forget. The framework treats the format as load-bearing and provides automated detection so the operator doesn't have to enforce manually.

### Model Specificity
General. Any agent given freedom in commit-message wording will drop the ID under any pressure.

## Layering

### Layer Depth
First-order with structural reinforcement. Meta-layered with:
- The hook auto-corrects (auto-moves the task file) when the ID is present
- The hook is idempotent on re-push (file already in `completed/` → no-op)
- AISDLC-220 chore commit subject is itself excluded from the chain (HEAD-is-auto-close-chore predicate at line 158)

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--auto-task-move-mechanical-not-llm` — the structural counterpart
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the chain ordering
- `ai-sdlc--attention-director--commit-format-with-task-id` — the prompt-side direction

### Guards Pattern
Guards the lifecycle-close-in-same-PR pattern (Done semantics in CLAUDE.md): the task file moves atomically with the work commit in the same PR.

### Based On Assumption
Format compliance via prompt is unreliable for high-frequency operations. Structural detection compensates by *acting on* the format when present and by being idempotent when not.

## Effectiveness

### Evidence of Effectiveness
- Hermetic test at `check-task-moved.test.mjs`.
- Idempotency check on second push (line 158).
- Skip via `AI_SDLC_SKIP_TASK_MOVE=1` documented as "deferral" rather than disable.

### Potential Weaknesses
- The format check only catches task IDs in *commit subjects*, not bodies — an agent could put the ID in the body and the hook would miss it.
- Case-insensitive match could false-positive on `(aisdlc-foo)` if the regex matched, but the `[0-9]+` constraint prevents this.
- The pattern is specific to `AISDLC-` prefix; other prefix conventions wouldn't match.

### Comparable Approaches
GitHub's "Closes #N" convention is similar but at merge time, not push time. AI-SDLC's distinction is the push-time auto-move with idempotent retry.

## Theory Linkage

Supports **error-theory** in the architectural direction by replacing prompt-level format compliance with structural detection. Supports **autonomy-theory** by enabling end-to-end mechanical completion (push → task-move → auto-merge → branch-delete) without operator intervention.
