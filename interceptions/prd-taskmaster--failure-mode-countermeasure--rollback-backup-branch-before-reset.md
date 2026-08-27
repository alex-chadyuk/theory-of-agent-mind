# Interception: Backup Branch Before Destructive git reset --hard

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Irreversible destructive rollback — `git reset --hard` to a checkpoint tag would discard all uncommitted/unmerged work since the checkpoint, with no undo path. Specifically counters: (a) accidental rollbacks, (b) rollbacks invoked under user mistake about the target task ID, (c) loss of in-progress experimental work
- **Delivery Mechanism**: structural-constraint (shell script) + interactive yes/no gate
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/.taskmaster/scripts/rollback.sh`
- **Lines**: 23-44
- **Quote**:
> echo "🔄 Rolling back to ${TAG}..."
>
> # Safety check
> echo "⚠️  This will:"
> echo "  - Discard all changes after Task ${TASK_ID}"
> echo "  - Reset to checkpoint-task-${TASK_ID}"
> echo "  - Preserve current work in rollback-backup branch"
> echo ""
> echo "Continue? (yes/no)"
> read -r CONFIRM
>
> if [ "$CONFIRM" != "yes" ]; then
>   echo "❌ Rollback cancelled"
>   exit 0
> fi
>
> # Create backup branch of current state
> BACKUP_BRANCH="rollback-backup-$(date +%Y%m%d-%H%M%S)"
> git checkout -b "$BACKUP_BRANCH"
> git checkout main
>
> echo "💾 Backed up current state to: ${BACKUP_BRANCH}"
>
> # Reset to checkpoint
> git reset --hard "${TAG}"

- **File**: `prd-taskmaster/.taskmaster/scripts/rollback.sh`
- **Lines**: 16-21
- **Quote** (precondition tag check):
> # Check if tag exists
> if ! git tag -l | grep -q "^${TAG}$"; then
>   echo "❌ Error: Checkpoint tag '${TAG}' not found"
>   echo "Available checkpoints:"
>   git tag -l "checkpoint-task-*" | sort -V
>   exit 1
> fi

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 266
- **Quote**:
> - **Rollback**: If user says "rollback to task X", run `bash .taskmaster/scripts/rollback.sh X`

## The Interception

### Trigger
Triggered when the user says "rollback to task X" during autonomous execution. The agent invokes `rollback.sh <task_id>`. The interception fires inside the script at three checkpoints:

1. Tag-existence precondition (line 16-21) — refuses to proceed if `checkpoint-task-N` does not exist; lists available tags.
2. Interactive yes/no gate (line 31-37) — requires literal `yes` to proceed; any other response cancels.
3. Backup-branch creation (line 39-44) — wraps `git reset --hard` with a `git checkout -b rollback-backup-<timestamp>` immediately prior.

### Redirect
Three-layer redirect:
- If tag missing: redirect to listing available checkpoints (helps the user pick the right one).
- If user says anything but `yes`: redirect to no-op exit 0 (cancellation is the safe default; not even `y` or `Y` is accepted).
- After confirmation: redirect to backup-then-reset (the destructive operation is preceded by a non-destructive snapshot).

### Mechanism
**Defence in depth** at three independent layers:

1. **Precondition check**: tag must exist. Failure case: silent reset to nowhere (would error or no-op).
2. **Confirmation gate**: literal `yes` required. The string match is exact (`!= "yes"`) — no fuzzy matching, no Y, no Yes, no enter. This is unusually strict and may be deliberate friction.
3. **Backup-before-destroy**: `git checkout -b rollback-backup-$(date +%Y%m%d-%H%M%S)` creates a branch from the current state *before* `git reset --hard`. The current commit becomes the tip of the backup branch and is recoverable indefinitely (until garbage-collected, which `reflog` extends).

The script also appends a rollback note to `progress.md` (lines 53-65) — observability layer.

## Failure Mode Analysis

### What Goes Wrong Without This
- `git reset --hard` to a checkpoint tag without a backup loses uncommitted work, in-progress branches, and any unmerged experimental commits *between* the checkpoint and HEAD. Recovery requires `git reflog` — possible but unreliable, especially across sessions or after garbage collection.
- Without confirmation, an LLM that misinterprets "let me show you what rollback would do" as "do the rollback" silently destroys work.
- Without tag-existence check, a typo in the task number (`rollback to task 100` when only 1-30 exist) would either error confusingly or — worse — match a different checkpoint pattern.

### How Common Is This Failure
Rollbacks are first-class user commands in the framework (`SKILL.md` line 266: "If user says 'rollback to task X' at ANY TIME"). Given the framework's autonomous-execution modes can run for many tasks, the probability that *some* rollback is invoked over a project's lifetime is high. The probability of a *mistaken* rollback (wrong task ID, premature) is non-trivial.

LLM-specific failure: agents frequently take user requests literally without verifying preconditions. A user saying "actually maybe I should roll back" could be parsed as a command rather than an intention.

### Model Specificity
General. Particularly relevant for models that aggressively follow shell-execution instructions without verification (most agents).

## Layering

### Layer Depth
**First-order on destructive action**, but layered with three sub-defences (precondition, confirmation, backup) inside a single script. The script itself is a layer over the framework's broader **fail-soft / hard-stop bimodal**: rollbacks are *destructive* (so hard-stop with confirmation) while task failures are *fail-soft* (skip and continue). The rollback script's sub-layers reflect this asymmetry.

### Related Interceptions
- `prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker` — the upstream interception that *creates* the conditions where rollback is needed (skipped tasks accumulate, human decides to roll back at USER-TEST)
- `prd-taskmaster--failure-mode-countermeasure--crash-state-resume-detection` — the sibling crash-recovery mechanism
- `prd-taskmaster--behavioral-guardrail--never-do-eight-item-list` (item 8: "Force push to main/master") — same instinct against destructive git operations
- `prd-taskmaster--attention-director--preflight-environmental-routing` — the agent must run preflight before recommending rollback (would surface the existing checkpoint list)

### Guards Pattern
- `recovery` behavioral pattern (the canonical "what to do on failure" recovery affordance)
- `commit-discipline` behavioral pattern — checkpoint tags + branch-per-task is the precondition that makes rollback granular
- `cascade-model` threat model — rollback is the last-resort cascade-recovery layer

### Based On Assumption
- `prd-taskmaster--threat-model--rollback-as-destructive-by-default`
- `prd-taskmaster--user-interaction--user-may-mistype-task-id`
- `prd-taskmaster--agent-capability--platform-capability-bash-interactive-input` — the framework assumes the agent can pass through interactive `yes/no` prompts to the user (this assumption is fragile in non-interactive environments)
- `prd-taskmaster--development-workflow--git-as-recovery-substrate`

## Effectiveness

### Evidence of Effectiveness
- **Three-layer defence** (tag check + yes/no + backup branch) — each layer addresses a different failure mode independently.
- **Explicit warning text** before the prompt enumerates exactly what will happen ("Discard all changes after Task X / Reset to checkpoint-task-X / Preserve current work in rollback-backup branch") — informed consent.
- **Backup branch is timestamped** — multiple rollbacks in one session do not collide on branch names.
- **Available-checkpoints listing** on tag failure — turns an error into a guided correction.
- **Rollback note appended to progress.md** — preserves audit trail; the rollback itself becomes a logged event.
- **Strict `yes` matching** — prevents accidental confirmation from auto-completion or fat-finger typing.

### Potential Weaknesses
- **Interactive prompt requires a TTY** — in fully autonomous (non-interactive) shell contexts, `read -r` may block forever or auto-fail; the agent must be in an interactive session. This is fragile in some Claude Code deployments.
- **Backup branch is named `rollback-backup-<timestamp>` only** — over many rollbacks, the workspace accumulates these branches with no automated cleanup. The script does not warn about backup-branch hygiene.
- **`git checkout -b` may fail silently** if the workspace has uncommitted changes — the script does not check `git status` before branching. A dirty working tree could cause the backup to capture a partial state.
- **`git checkout main` assumes `main` is the canonical branch** — projects using `master` or trunk-based branches break here.
- **No undo for the rollback itself** — once `git reset --hard` runs, the only undo is the backup branch. The script does not explain how to restore from the backup if the user changes their mind (it does mention "Review backup: git checkout ${BACKUP_BRANCH}" in next-steps output but not how to *merge it back*).
- **The agent could bypass the script** and run `git reset --hard` directly — there is no enforcement preventing this; the interception is only effective if the agent uses `rollback.sh`.
- **`progress.md` note is appended even on cancellation in some shells** if the script exits before that point — actually checked, the note is only appended after the reset, so this is not an issue. But the audit-trail completeness depends on script-execution success.

### Comparable Approaches
- BMAD's `behavioral-guardrail--never-auto-push` is the closest sibling — both use a "structurally prevent the destructive default" approach.
- Get-Shit-Done has a similar pattern for backup-before-destroy operations.
- Spec Kit relies on git history alone without an explicit rollback affordance — less sophisticated.
- Claude Code's worker-mode includes similar git safety patterns.
- The triple-layer defence (tag check + yes/no + backup) is more thorough than most peer frameworks' rollback affordances.

## Layering Note

This interception sits at the bottom of the framework's failure-recovery stack. The `failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker` is the *prevention* layer (don't get stuck); the every-5-tasks USER-TEST gate is the *detection* layer (surface accumulated failures); `rollback.sh` is the *recovery* layer (undo the damage if detection determines the run has gone wrong). Together they form a complete cascade-handling stack.
