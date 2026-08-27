# Pattern: Chore-Commit-After-Failed-Gate Recovery

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: recovery (with commit-discipline component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CLAUDE.md (Hooks section, items 2 and 3)
- **Lines**: in CLAUDE.md "Hooks"
- **Quote**:
> 2. **`scripts/check-task-moved.sh`** — auto-moves backlog task file from `backlog/tasks/` to `backlog/completed/` when any commit in the push range has `(AISDLC-N)` in its subject and the file is still in tasks/. … stages the move, commits as `chore: auto-close AISDLC-N (AISDLC-220)`, and exits 1 with "re-run git push". Idempotent on the second push (file already in completed/ or HEAD is auto-close chore predicate).
>
> 3. **`scripts/check-attestation-sign.sh`** — auto-signs DSSE attestation when `<worktree>/.active-task` exists, `<worktree>/.ai-sdlc/verdicts/<task-id-lower>.json` exists, and no envelope at HEAD. Commits the envelope as a separate `chore: auto-sign attestation for <task-id>` and exits 1 with "re-run git push". Idempotent on the second push (envelope-at-HEAD or HEAD-is-auto-sign-chore predicate).

### Additional Occurrences

**Step 11a push loop** (`commands/execute.md` lines 847-875): a 2-attempt loop expecting the first push to trigger a chore commit + exit 1, then the second push to proceed cleanly:
> 1st `git push` → coverage gate passes → attestation hook spots the verdict file … signs the envelope … git-add + git-commit … exits 1 with "re-push required" message.
> 2nd `git push` → coverage gate passes → attestation hook sees the envelope file already present at the new HEAD → exits 0 (idempotent) → push proceeds normally to origin.

**Step 10 task-Done chore** (`commands/execute.md` lines 778-814): the slash command body deliberately commits the task-Done file move as a *separate* chore commit so the developer's commit stays clean. Same shape: dedicated commit for the lifecycle action.

**Rebase re-sign chore** (`commands/rebase.md` Step 5): after a rebase that changes contentHash, the slash command body commits a `chore: re-sign review attestation after rebase` commit before pushing.

**AISDLC-88 sanitisation** (`commands/execute.md` lines 791-810, `commands/rebase.md` lines 252-267): chore-commit messages are sanitised for CI-skip magic tokens before staging, even though the pre-push hook also checks — defense in depth.

## Pattern Description

When a pre-push gate detects a missing-but-derivable artefact (task file not moved to completed/, attestation envelope not signed, re-attestation needed post-rebase), the gate:

1. **Performs the missing work mechanically** (move file, sign envelope, etc.)
2. **Commits the result as a separate `chore: ...` commit** rather than amending an existing commit
3. **Exits 1 with a "re-run git push" message** so the operator's next push proceeds with the new HEAD
4. **Is idempotent**: on the re-run, the hook detects the chore commit is already at HEAD and exits 0

The pattern is used for three pre-push remediations:

| Gate | Remediation | Chore commit message |
|------|-------------|---------------------|
| `check-task-moved.sh` | Move `backlog/tasks/<id>.md → backlog/completed/<id>.md` | `chore: auto-close AISDLC-N (AISDLC-220)` |
| `check-attestation-sign.sh` | Sign DSSE envelope at `.ai-sdlc/attestations/<head-sha>.dsse.json` | `chore: auto-sign attestation for <task-id>` |
| `/ai-sdlc rebase` Step 5 | Re-sign attestation if `contentHash` changed | `chore: re-sign review attestation after rebase` |

The pattern is also used proactively by the slash command (Step 10 task-Done chore), not just reactively by hooks.

## Underlying Theory

The framework's belief: **automated remediation of a missing artefact must be transparent to the operator (visible chore commit) and idempotent (re-run is a no-op), and must never amend an existing commit (the original commit may be reviewed/signed/attested-against).** Without the chore-commit pattern:

- Amending the developer's commit would change its SHA, invalidating any attestation bound to that SHA
- Hidden remediation (e.g., editing files in place without committing) would surface as untracked changes at the next git operation, confusing the operator
- A non-idempotent retry would either double-apply the remediation (two task moves) or fail-loop on the second push

The exit-1 + re-push pattern reflects the framework's preference for **explicit operator feedback over silent transparency**: the operator sees "re-run git push" and learns what the hook did, rather than the push silently incorporating the chore commit.

The pattern composes with the load-bearing pre-push gate order (coverage → task-move → attestation-sign): each gate produces its own chore commit at its own SHA, and the order is enforced because `contentHashV4` binds `{path, headBlobSha}` per file — if the task-move chore ran *after* attestation-sign, the envelope would hash the old path and fail CI verification.

## Mechanism

### Structure

```
First push:
  git push -u origin <branch>
    └── pre-push hook chain (each is independent):
        gate_N:
          if missing artefact detected:
            perform the work
            git add <file>
            git commit -m "chore: <description> (<task-id>)"
            exit 1 ("re-run git push")
          else:
            exit 0 (idempotent — work already done)

Second push:
  git push -u origin <branch>
    └── pre-push hook chain:
        gate_N: detects chore commit at HEAD or artefact present → exit 0
    └── push proceeds normally
```

### Enforcement

- The pre-push hook scripts have `set -euo pipefail` so any sub-step failure aborts the chain immediately
- Each hook script has a colocated `.test.mjs` (`scripts/<name>.test.mjs`) with idempotency tests
- The chore commit message includes the task ID in parens so it's grep-able and the failure-pattern playbook can recognise auto-generated chore commits
- The chore body is sanitised for `[skip ci]`-family tokens via `sed -E` so the chore commit fires CI (the agent doesn't accidentally suppress CI when describing a sanitisation)
- The 2-attempt push loop in Step 11a (`commands/execute.md`) expects exactly this pattern — anything beyond 2 is a real failure

### Variations

- **Reactive (hook-side)**: hook detects missing artefact → commits chore → exit 1
- **Proactive (slash-command-side)**: Step 10 commits task-Done chore so the dev's commit stays clean
- **Conditional (rebase re-sign)**: re-sign only when `contentHash` changed — same chore-commit pattern but gated
- **Docs-only auto-approve** (AISDLC-215): when verdict file is missing AND changeset is docs-only, synthesise a transient verdicts file → sign → chore commit

## Cross-References

### Relies On Assumptions
- Amending commits is dangerous (breaks attestations, confuses reviewers)
- Explicit chore commits are clearer than silent edits
- Idempotency on the second push is structurally enforceable (predicates: file present, HEAD is chore commit)
- Pre-push hook order matters for hash-bound artefacts (load-bearing order)

### Protected By Interceptions
- `set -euo pipefail` in `.husky/pre-push` aborts on first failure
- The `check-skip-ci-marker.sh` belt-and-braces backstop catches CI-skip tokens that leaked past Step 10/Step 5 sanitisation
- The conventional-commit lint (`commit-msg` hook) catches malformed chore subjects
- Test files (`scripts/<name>.test.mjs`) lock in idempotency contracts

### Composes With Patterns
- `ai-sdlc--organizational--pre-push-gate-load-bearing-order`
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate`
- `ai-sdlc--behavioral--idempotent-on-rerun`
- `ai-sdlc--organizational--task-lifecycle-atomic-with-pr`

### Instances Across Frameworks
- **Claude Code** `claude-code--behavioral--git-safety-protocol.md` — "Always create NEW commits rather than amending" is the same rule, but applied to commit failure recovery (after a pre-commit hook fails) rather than to gate remediation
- **PRD-Taskmaster** has no comparable hook-driven chore-commit pattern
- **BMAD** has no comparable pattern
- AI-SDLC is the only analyzed framework with a normative chore-commit pattern for pre-push gate remediation

### Theory Linkage
Serves **error-theory** (architectural): the framework treats missing artefacts as recoverable mechanical failures, with the chore-commit pattern as the structural recovery. Also serves **autonomy-theory** (graduated-autonomy): the gate's mechanical autonomy ends at "commit + ask for re-push", not at "silently complete the push" — the operator stays in the loop.

## Economic Attributes
- **Cost Tier**: low (one extra commit + re-push per remediation)
- **When to Skip**: idempotent — second push is a no-op; safe to omit when the artefact is already present
- **Tradeoff**: gains explicit operator feedback + amend-safety at the cost of a second `git push` invocation per task
