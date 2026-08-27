# Assumption: A Backup Branch Plus Hard-Reset Is Sufficient Recovery from Bad Work

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/.taskmaster/scripts/rollback.sh
- **Lines**: 23-49
- **Quote**:
> echo "🔄 Rolling back to ${TAG}..."
> # Safety check
> echo "⚠️  This will:"
> echo "  - Discard all changes after Task ${TASK_ID}"
> echo "  - Reset to checkpoint-task-${TASK_ID}"
> echo "  - Preserve current work in rollback-backup branch"
> ...
> # Create backup branch of current state
> BACKUP_BRANCH="rollback-backup-$(date +%Y%m%d-%H%M%S)"
> git checkout -b "$BACKUP_BRANCH"
> git checkout main
> echo "💾 Backed up current state to: ${BACKUP_BRANCH}"
> # Reset to checkpoint
> git reset --hard "${TAG}"

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 762-793 (embedded `_SCRIPT_ROLLBACK`) — same pattern: backup branch via `git branch "$BACKUP_BRANCH"`, then `git reset --hard "$TAG"`. No `git stash`, no integrity check on working tree.
- **File**: prd-taskmaster/.taskmaster/scripts/rollback.sh, Lines 30-37 — interactive confirmation: "Continue? (yes/no)" with `read -r CONFIRM`.
- **File**: prd-taskmaster/SKILL.md, Lines 266 — "**Rollback**: If user says 'rollback to task X', run `bash .taskmaster/scripts/rollback.sh X`" — rollback is a top-level user command.

## The Assumption

PRD-Taskmaster's recovery story for bad work is: create a backup branch (`rollback-backup-<timestamp>`), then `git reset --hard` to a known-good checkpoint tag, log a rollback note in `progress.md`. The framework treats this as sufficient. The destructive `git reset --hard` is gated on a `yes` confirmation but no other safeguards (no `git stash` for untracked work, no commit-and-tag of the current state before resetting, no validation that the backup branch was actually created). The 2-step pattern (backup-branch + hard-reset) is the framework's universal recovery primitive.

## Why This Is an Assumption

A more cautious framework would (a) use `git stash` to preserve untracked work, (b) require the working tree to be clean before reset, (c) require a separate confirmation per file lost, (d) atomically tag-and-merge the current state before resetting, (e) integrate with reflog warnings. PRD-Taskmaster trusts the backup-branch-creation step as the safety net. The dogfood `rollback.sh` does `git checkout -b "$BACKUP_BRANCH"` then immediately `git checkout main` (lines 41-42) — switching branches before reset preserves committed work but loses uncommitted files via the subsequent hard-reset.

## Implications

- A user with uncommitted work-in-progress files at the moment of rollback loses them — `git reset --hard` with the backup branch only preserving committed history.
- The `main` branch is hardcoded as the destination after backup creation; users on a non-main trunk lose their work entirely.
- The dogfood `rollback.sh` order of operations (`git checkout -b backup; git checkout main; git reset --hard tag`) means the backup branch is created from main's tip rather than from the current working state — a subtle bug.
- The embedded `_SCRIPT_ROLLBACK` differs: it does `git branch "$BACKUP_BRANCH"` (which preserves the current ref state) then `git reset --hard` — likely safer than the dogfood version. The two implementations diverge.
- Rollback is offered as a self-service primitive ("rollback to task X") with no review of WHAT will be lost — the user must read the available checkpoints and pick one without seeing diffs.

## Dependencies and Conflicts

### Depends On
- Working tree state at rollback time is in a recoverable shape (no uncommitted critical work).
- The backup branch creation succeeds atomically before reset.
- Users understand `git reset --hard` semantics.
- The reflog (a deeper safety net) is enabled — but the framework doesn't explain or rely on this.

### Conflicts With
- Frameworks with non-destructive recovery (snapshot-based, copy-on-write).
- Workflows where uncommitted work is normal (long-running edits across days).
- Frameworks that require multi-step confirmation per destroyed file.

### Related Patterns
- Backup-branch-before-destructive-action as `behavioral/recovery`.
- Confirmation gate ("yes"/"no") as `behavioral-guardrail`.
- Append-only progress.md as forensic-trail.

### Related Interceptions
- Interactive `Continue? (yes/no)` confirmation in rollback.sh.
- "Available checkpoints" listing on tag-not-found (rollback.sh:18-19) — fail-loudly.
- Backup-branch creation BEFORE hard-reset.

### Theory Linkage
- **threat-model / environment-adversarial**: the framework treats "bad work that should be undone" as a recoverable environmental event with structural recovery.
- **error-theory** (architectural): rollback is a system-level operation, not a moral / motivational redo.
- **autonomy-theory** (graduated-autonomy): rollback is permitted to the agent under user-typed trigger, but with confirmation gates.
