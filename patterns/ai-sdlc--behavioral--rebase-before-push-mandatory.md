# Pattern: Rebase-Before-Push Mandatory

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 38-40, 150-156
- **Quote**:
> ### Why rebase-before-push is mandatory
>
> In an autonomous-loop / parallel-execution environment, `main` moves while your task runs. If you push a branch that was current at start-of-task but stale at end-of-task, the PR opens BEHIND `main`, GitHub auto-merge cannot proceed without a rebase, and the operator has to either rebase manually or wait for a follow-up commit to retrigger CI on the rebased SHA. **Cost per occurrence: 2x CI cycles + manual operator action + delay before merge.** Multiplied across the autonomous-loop pattern, this is a real waste. The fix is unconditional: **fetch + rebase before every push, every time, even if you "just" started the task moments ago.**
>
> - `git fetch origin main` followed by `git rebase origin/main` — this is **mandatory**, not conditional on whether you "think" main has moved.

### Additional Occurrences

**CLAUDE.md "Git Flow" section**:
> - **Always rebase** feature branches onto main; never merge main in.
> - Update branch: `git fetch origin && git rebase origin/main`, then `git push --force-with-lease`.
> - Never `gh api pulls/N/update-branch` with merge method. Keep linear history.

**Execute Step 10.5** (`commands/execute.md` lines 591-690): a second pre-sign rebase even after the developer's rebase, on the theory that main may have moved during review. The hash oracle (`sign-attestation.mjs --print-content-hash`) decides whether re-review is required.

**Force-with-lease only** (`agents/developer.md` line 31): the rebase changes the SHA, so `--force-with-lease` is required; `--force` (no lease) is forbidden because it can clobber concurrent work.

**Skip-skipping clause** (`agents/developer.md` line 40):
> The user-memory note `feedback_pull_main_proactively.md` documents this contract: `git fetch origin main && git rebase origin/main` is not a reactive cleanup step after a conflict surfaces — it is a proactive precondition of every push.

## Pattern Description

The developer must run `git fetch origin main && git rebase origin/main` immediately before every `git push`. The rebase is **unconditional**: no heuristic about whether main moved, no skip on "I just started the task." After the rebase, the push must use `--force-with-lease` (the rebase changed the SHA so a regular push would be rejected; `--force` without a lease is forbidden because it can clobber concurrent work).

The same pattern is applied at multiple layers:

1. **Developer subagent**: rebase before push as part of Definition of Done
2. **Execute Step 10.5**: a *second* pre-sign rebase, with `contentHash` oracle deciding whether to re-spawn reviewers if main moved into the same files
3. **`/ai-sdlc rebase`**: the rebase-resolver subagent is a dedicated rebase actor for stale PRs
4. **Auto-rebase workflow** (`.github/workflows/auto-rebase.yml`): CI-side rebase for cases the local rebase missed

The rationale is repeated literally in every layer: a PR opened behind main costs 2x CI cycles + manual operator action + merge delay.

## Underlying Theory

The framework's belief: **in an autonomous-loop environment, `main` moves continuously, and the cost of a stale push is structurally borne by the operator, not the agent.** Therefore the agent must treat rebase-before-push as a precondition of every push, not as a recovery step after conflict surfaces.

Two mechanisms make the rule sticky:

1. **Cost externalisation**: the 2x CI cycle cost is named explicitly so the agent understands the failure mode is not "PR opens behind main" (which sounds recoverable) but "operator must intervene" (which sounds bad).
2. **Skip-killing**: the rule pre-empts the most likely rationalisation ("I just started, main can't have moved") by making the rebase unconditional. The agent is forbidden from a savings heuristic.

The pattern also reflects the framework's belief that **linear history is non-negotiable** — `gh api pulls/N/update-branch` with merge method is forbidden because merge commits on feature branches break the linear-history invariant the merge-queue rollup relies on.

## Mechanism

### Structure

```
For every push:
  cd $worktree
  git fetch origin main                          # always, no skip heuristic
  git rebase origin/main                         # always, even if "just" started
  if conflicts:
    if mechanical (per rebase-resolver rules):
      resolve in-place
    elif semantic:
      git rebase --abort
      escalate via return JSON
  git push --force-with-lease --set-upstream origin HEAD
                                                  # never --force without lease
                                                  # never --force to main/master
```

### Enforcement

- The developer prompt has a dedicated `## Why rebase-before-push is mandatory` section with an essay-style explanation of the failure mode
- CORRECT-behavior and WRONG-behavior code blocks bracket the rule, making the mistake visually distinct
- The `--force` (no lease) variant is in `agent-role.yaml` `blockedActions`, so the PreToolUse hook denies it regardless of agent intent
- `--force-with-lease` to `main`/`master` is forbidden at the rebase-resolver agent ("Refuse early in the run if the current branch resolves to either name")
- The husky pre-push hook (`scripts/check-attestation-sign.sh`) and the merge-queue rollup (`ai-sdlc/pr-ready`) are downstream guards that catch agents who skip the rebase
- The framework runs *two* rebases per pipeline: developer rebase-before-push AND execute Step 10.5 pre-sign rebase, with the second rebase guarded by the `contentHash` oracle for the rare case main moves during review

### Variations

- **Developer subagent**: unconditional rebase before push as part of DoD
- **Execute Step 10.5**: pre-sign rebase + conditional re-review (if `contentHash` changed)
- **Rebase-resolver**: dedicated rebase actor invoked via `/ai-sdlc rebase <pr>` when a PR is stale post-merge
- **Auto-rebase workflow**: CI-side rebase as last-resort recovery

## Cross-References

### Relies On Assumptions
- Main moves continuously in an autonomous-loop environment (empirically true in the AI-SDLC dogfood project)
- The cost of a stale PR (2x CI cycles + operator action) is structurally borne by the operator
- Linear history is required for the merge-queue strategy
- `--force-with-lease` is sufficient defence against clobbering concurrent pushes

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook denies `git push --force*` (no-lease variant)
- `agent-role.yaml` blockedActions includes `git push --force*`
- The rebase-resolver subagent refuses to push to `main`/`master`
- The merge-queue rollup `ai-sdlc/pr-ready` enforces a single required check that catches stale PRs

### Composes With Patterns
- `ai-sdlc--cognitive--goal-backward-definition-of-done` (rebase is one of the 4 DoD deliverables)
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` (rebase conflict resolution)
- `ai-sdlc--behavioral--one-ci-run-per-pr-via-draft-flip`
- `ai-sdlc--behavioral--force-with-lease-as-only-force-variant`

### Instances Across Frameworks
- **PRD-Taskmaster** `prd-taskmaster--behavioral--commit-discipline-atomic-task-commits.md` — atomic commits but no rebase-before-push pattern (PRD-Taskmaster doesn't have an autonomous orchestrator that needs this defence)
- **Claude Code** `claude-code--behavioral--git-safety-protocol.md` — git safety, but no rebase-before-push mandate (Claude Code is not autonomous-loop)
- **BMAD** does not have a comparable rebase-before-push pattern — emerges from the autonomous-loop / parallel-execution context

### Theory Linkage
Serves **error-theory** (architectural side): the framework treats main-moving-during-task as an architectural fact of the autonomous-loop environment, and the rebase-before-push is the structural defence. Also serves **autonomy-theory** (graduated-autonomy): the agent is trusted with the rebase precisely because the mechanical conflict patterns are delegable and the semantic ones escalate.

## Economic Attributes
- **Cost Tier**: low (one `git fetch` + `git rebase` per push; no LLM tokens)
- **When to Skip**: never — unconditional
- **Tradeoff**: gains 1-CI-per-PR economics and operator non-intervention at the cost of one extra git operation per push (and occasional mechanical conflict resolution)
