# Interception: Rebase-Before-Push Unconditional Mandate

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: PR opens behind `main` — agent pushes without rebase, GitHub auto-merge cannot proceed, operator must rebase manually or wait for follow-up commit, 2x CI cycles + manual operator action per occurrence
- **Delivery Mechanism**: explicit "Hard rule" mandate in `developer.md` Definition of Done + structural mandate via `--force-with-lease` requirement
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 30-34
- **Quote**:
> A task is NOT done until you have:
> 1. Committed the work
> 2. **Rebased onto `origin/main`** (`git fetch origin main && git rebase origin/main`)
> 3. **Pushed the branch to `origin`** (`git push --force-with-lease --set-upstream origin HEAD` — the rebase changed the SHA, so `--force-with-lease` is required ...)
> 4. **Opened a pull request as DRAFT** ...
>
> > **Hard rule: you MUST rebase, push, and open the PR.**

- **File**: ai-sdlc/CLAUDE.md ("Git Flow")
- **Quote**:
> **Always rebase** feature branches onto main; never merge main in.
> Update branch: `git fetch origin && git rebase origin/main`, then `git push --force-with-lease`.

## The Interception

### Trigger
The agent's push step. The framework treats every push as requiring a prior rebase (proactive precondition, not reactive cleanup).

### Redirect
Run `git fetch origin main && git rebase origin/main` before every push. Then push with `--force-with-lease` (required because rebase changed the SHA). The "Hard rule" framing makes the requirement non-negotiable.

### Mechanism
- Prompt-level mandate in developer.md (Definition of Done + bottom Required Fields section).
- Reinforced in CLAUDE.md, SKILL.md.
- Structural mandate via `--force-with-lease` being the only permitted force-form (the lease semantics require the rebase to have happened against the current remote).

## Failure Mode Analysis

### What Goes Wrong Without This
PR opens behind main. `auto-enable-auto-merge.yml` sets `--auto`, but GitHub can't auto-merge a behind-main PR with the queue's squash strategy. Operator rebases manually OR a follow-up commit retriggers CI on the rebased SHA. Either way: 2x CI cycles + manual operator action + merge delay.

The cost framing is explicit in the prompt: this is *the* economic justification for the mandate.

### How Common Is This Failure
The framework's `feedback_pull_main_proactively.md` user-memory note documents this as a recurring failure observed in real operator interaction.

### Model Specificity
General LLM conditional-optimisation tendency.

## Layering

### Layer Depth
First-order behavioral guardrail with cost-quantified rationale. Layered with:
- `ai-sdlc--thought--prurl-set-no-rebase-success-confusion` — thought-layer counterpart
- The CORRECT/WRONG exemplar blocks in developer.md
- The merge-queue's strategy that requires rebased PRs

### Related Interceptions
- `ai-sdlc--thought--prurl-set-no-rebase-success-confusion`
- `ai-sdlc--thought--my-role-ends-at-commit`
- `ai-sdlc--behavioral-guardrail--draft-pr-until-attestation-complete`
- `ai-sdlc--failure-mode-countermeasure--linear-history-rebase-not-merge`

### Guards Pattern
Guards the rebase-before-push pattern. Reinforces the proactive-precondition framing.

### Based On Assumption
Main moves while tasks run in parallel; the cost of rebasing once per push (cheap) is much lower than the cost of merging a behind-main PR (expensive). The asymmetry justifies unconditional rebase.

## Effectiveness

### Evidence of Effectiveness
- Cost quantified per occurrence (2x CI cycles + manual operator action).
- Provenance: feedback_pull_main_proactively.md user-memory note.
- Reinforced across four files with consistent wording.

### Potential Weaknesses
- Verbal mandate; no structural prevention of push-without-rebase.
- The `--force-with-lease` form *does* require rebase semantically (the lease would refuse if remote moved without rebase), but a non-force push can still happen if the branch is ahead-only.

### Comparable Approaches
Most frameworks have conditional rebase ("rebase if behind"). AI-SDLC's distinction is the unconditional mandate with cost justification.

## Theory Linkage

Supports **economic-theory** at the cost-asymmetry level: small upfront cost beats large back-end cost. Supports **quality-theory** in the outcome-correct direction: success is "PR merges cleanly" not "code committed."
