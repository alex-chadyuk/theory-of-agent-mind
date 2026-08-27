# Interception: Refuse Force-Push to Main or Master

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Direct rewrite of the project's protected trunk — even with `--force-with-lease`, force-pushing to `main`/`master` would rewrite shared history and break every open PR
- **Delivery Mechanism**: Branch-name check in rebase-resolver subagent + CLAUDE.md ("Never force-push to main/master")
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 41-44
- **Quote**:
> 3. **Never push to `main` or `master`.** Refuse early in the run if the current branch resolves to either name. The agent-role.yaml block list already forbids `git push --force*`; this is the same rule extended to `--force-with-lease` because the harm model is identical at the branch tip we never own.

Reinforced at:
- **File**: ai-sdlc-plugin/agents/rebase-resolver.md (lines 166-172)
- **Quote**: 
> BRANCH=$(git rev-parse --abbrev-ref HEAD)
> if [ "$BRANCH" = "main" ] || [ "$BRANCH" = "master" ]; then
>   echo "ERROR: refusing to force-push $BRANCH"
>   exit 1
> fi

- **File**: ai-sdlc/CLAUDE.md ("PRs" section)
- **Quote**: "**Never force-push to main/master.**"

## The Interception

### Trigger
Any push from a rebase-resolver or developer agent context where the resolved branch is `main` or `master`. The rebase-resolver checks at Step 1 (plan) and refuses to start; the push step (in the slash command body) also checks before invoking `git push`.

### Redirect
Early refusal — the rebase-resolver returns `outcome: failed` with `escalationReason` and stops. No alternative is offered because pushing to `main` is never the correct action for an agent.

### Mechanism
Two-layer enforcement:
1. **Prompt-level**: rebase-resolver.md Hard Rule 3 + the inline bash example.
2. **Branch-name check**: explicit `if [ "$BRANCH" = "main" ] || [ "$BRANCH" = "master" ]; then exit 1; fi` in the prompt's reference script. The check is run BEFORE the push command, so even if the agent assembles a force-with-lease command, the branch resolves to main → refuse.

This is a meta-interception: it patches the gap left by `agent-role.yaml`'s `git push --force*` block (which doesn't catch `--force-with-lease` against main).

## Failure Mode Analysis

### What Goes Wrong Without This
Agent rebases its feature branch onto `origin/main`, but somehow ends up checked out on `main` itself (worktree confusion, or `git checkout main && git rebase feature`). Force-with-lease to main would rewrite shared history. Every open PR's base changes. CI on every sibling PR re-runs. Auto-merge on the merge queue fails.

### How Common Is This Failure
The rebase-resolver was created specifically to handle multi-round rebases on feature branches, and the framework anticipated the case where the agent might confuse the branches (especially under parallel-runs + worktree isolation where context is easy to lose). The explicit branch-name check reflects this.

### Model Specificity
Generic LLM "execute the command I planned" behaviour — without the explicit branch-check, the model might force-push to whatever branch is currently checked out.

## Layering

### Layer Depth
Meta-interception. The `agent-role.yaml` `git push --force*` rule blocks raw `--force` but allows `--force-with-lease`; this rule patches the gap by adding a branch-name dimension. It guards against bypassing the force-push-without-lease rule via the lease form when the target is a protected branch.

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — the parent rule
- `ai-sdlc--failure-mode-countermeasure--linear-history-rule` — the bisect-friendly history pattern this protects
- `ai-sdlc--priority-override--single-push-owner-policy` — the rebase-resolver doesn't push (only the slash command does), additional structural barrier

### Guards Pattern
Guards the linear-history pattern at the protected-branch level. Reinforces the commit-discipline pattern's protection against shared-history rewrites.

### Based On Assumption
The harm model for force-pushing main is identical regardless of lease — both rewrite history shared by every contributor. Therefore the lease carve-out cannot apply to main.

## Effectiveness

### Evidence of Effectiveness
- Explicit reference script in the rebase-resolver prompt.
- The framework articulates the meta-rule ("same rule extended to `--force-with-lease` because the harm model is identical").
- Hermetic tests at `rebase-resolver.test.mjs`.

### Potential Weaknesses
- Relies on the prompt-level check; not enforced at the hook level for the `--force-with-lease` form.
- If `git rev-parse --abbrev-ref HEAD` returns something other than the literal `main` or `master` (e.g., a typo in branch name), the check fails open.

### Comparable Approaches
Standard pattern in mature frameworks. AI-SDLC's distinction is the explicit *articulation* of why the lease carve-out doesn't apply here — the framework treats this as a teachable meta-rule rather than a special case.

## Theory Linkage

Supports **error-theory** at the architectural level: protected-branch rewrites are a cascade-amplifier the framework cannot recover from cheaply, so the defense is preventive (refuse) rather than corrective (rollback). Demonstrates the framework's meta-rule reasoning style: each block is reasoned through, with carve-outs articulated.
