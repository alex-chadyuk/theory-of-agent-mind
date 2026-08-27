# Interception: Auto-Move Backlog Task File on Push (Mechanical, Not LLM)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Lifecycle drift from LLM-driven task closure — the developer subagent or a manual contributor forgets to move `backlog/tasks/<id>.md → backlog/completed/<id>.md`, so the task lingers as "open" forever even though the work merged
- **Delivery Mechanism**: `check-task-moved.sh` pre-push hook auto-moves when a commit subject in the push range contains `(AISDLC-N)` and the task file is still in `backlog/tasks/`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/check-task-moved.sh
- **Lines**: 1-13
- **Quote**:
> # AISDLC-220: Auto-move backlog task file to completed/ in the originating PR's
> # pre-push hook when the commit subject contains (AISDLC-N). This removes the
> # need for the retired `.github/workflows/backlog-task-complete.yml` workflow
> # (which created orphan chore PRs after merge per the "mechanical → hook, never
> # workflow" pattern).

## The Interception

### Trigger
Every `git push`. The hook scans commit subjects in the push range for `(AISDLC-N)` patterns. For each match:
- If `backlog/completed/aisdlc-N - *.md` already exists at HEAD → skip (idempotent).
- If `backlog/tasks/aisdlc-N - *.md` does not exist → skip (nothing to move).
- Otherwise → invoke `cli-task-complete` to move the file, commit as `chore: auto-close AISDLC-N (AISDLC-220)`, exit 1.

### Redirect
The hook *acts* — it moves the file and commits. Operator must re-push (the new chore commit is local-only after exit 1). Idempotent on the re-push (HEAD subject `chore: auto-close ...` triggers the second-push early exit at line 158).

### Mechanism
Bash + `cli-task-complete.mjs` (Node atomic helper). Loads task ID list from push range. Skips per-task if already-moved or no source. Invokes the Node helper. Stages the move via `git add backlog/tasks/ backlog/completed/`. Commits via `git commit --no-verify`. Exits 1 with documented re-push instructions.

## Failure Mode Analysis

### What Goes Wrong Without This
Pre-AISDLC-220 mechanism: `.github/workflows/backlog-task-complete.yml` created a separate follow-up PR to move the file after every merge. But GITHUB_TOKEN-pushed PRs don't fire CI or trigger `auto-enable-auto-merge`, producing orphan PRs that never auto-merged. Operator had to manually merge each task-move PR.

Moving to pre-push hook bundles the task-move with the originating PR. Atomic. Single PR per task.

### How Common Is This Failure
Every code task. The lifecycle close-in-same-PR is the dominant path.

### Model Specificity
N/A.

## Layering

### Layer Depth
First-order architectural countermeasure with structural sufficiency. Layered with:
- The `(AISDLC-N)` commit-subject convention (prompt-level)
- The idempotency check on HEAD subject (loop prevention)
- The atomic helper `cli-task-complete.mjs` (single source of truth for the move logic)
- The `--allow-already-done` flag (handles benign race between compgen pre-check and CLI invocation)

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--commits-must-include-aisdlc-id` — the prompt-level format
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the chain ordering
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — sibling pre-push gate

### Guards Pattern
Guards the lifecycle-close-in-same-PR pattern (Done semantics). Reinforces the "mechanical → hook" principle by extracting the move from the LLM context.

### Based On Assumption
File-move is mechanical when the source-of-truth (the commit subject's task ID) is parseable. The hook auto-corrects rather than failing.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-220 retires the orphan-PR pattern.
- Hermetic test at `check-task-moved.test.mjs`.
- Idempotent on re-push.
- Race-safe via `--allow-already-done`.

### Potential Weaknesses
- Task ID detection only on commit subjects, not bodies.
- The `cli-task-complete.mjs` must be built (`pnpm --filter @ai-sdlc/pipeline-cli build`) for the hook to work; the hook's error message points this out but doesn't auto-build.
- Skip via `AI_SDLC_SKIP_TASK_MOVE=1`.

### Comparable Approaches
PRD-Taskmaster has task lifecycle management but at a different gate point. AI-SDLC's distinction is the *push-time* auto-move tied to commit-subject pattern.

## Theory Linkage

Supports **externalization-theory** in the prosthetic-cognition direction: lifecycle state lives in filesystem (backlog/{tasks,completed}/), maintained by a hook, not the LLM. Anchors **compliance-theory** structure-based.
