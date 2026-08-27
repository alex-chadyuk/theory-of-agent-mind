# Interception: Always Rebase, Never Merge — Linear History Mandate

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Bisect-unfriendly history via merge commits — merging `main` into a feature branch creates merge commits, breaks `git bisect`, and makes change attribution ambiguous; downstream operators cannot answer "what change caused this regression" cheaply
- **Delivery Mechanism**: prompt-text mandate in `developer.md` + `CLAUDE.md` + `agent-role.yaml` `blockedActions: ['git merge*']` + structural enforcement via `--force-with-lease` + auto-merge-rebase queue
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc/CLAUDE.md ("Git Flow" section)
- **Quote**:
> - **Always rebase** feature branches onto main; never merge main in.
> - Update branch: `git fetch origin && git rebase origin/main`, then `git push --force-with-lease`.
> - Never `gh api pulls/N/update-branch` with merge method. Keep linear history.

- **File**: .ai-sdlc/agent-role.yaml
- **Lines**: 25
- **Quote**:
> blockedActions:
>   - 'git merge*'

- **File**: ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md (line 44)
- **Quote**: "Always rebase feature branches onto main. Never merge main into a feature branch."

## The Interception

### Trigger
Any operation that would merge main into a feature branch: `git merge origin/main`, `gh api pulls/N/update-branch` with merge method. Trigger fires at the tool-input layer.

### Redirect
Replace with rebase: `git fetch origin && git rebase origin/main`. Force-push with lease. Keep linear history.

### Mechanism
Multi-layer:
1. **Hook**: `agent-role.yaml` blocks `git merge*` patterns.
2. **Prompt**: developer.md + CLAUDE.md + SKILL.md all mandate rebase.
3. **Structural**: `auto-enable-auto-merge.yml` queue strategy is squash (per CLAUDE.md), so even merges that pass go through queue-strategy that produces linear history.

## Failure Mode Analysis

### What Goes Wrong Without This
Feature branch has 5 commits. Operator runs `git merge origin/main` to "update with latest." Merge commit is created. The feature branch's history is no longer linear. `git bisect` traversing the feature branch's history hits the merge commit and has to decide which parent to bisect. Operator cannot reliably attribute a regression.

### How Common Is This Failure
Common LLM convenience pattern — `git merge` is the most-trained command for "update branch." Without explicit prohibition, the agent reaches for it.

### Model Specificity
General.

## Layering

### Layer Depth
First-order failure-mode countermeasure with multi-layer enforcement. Layered with:
- The merge-queue's strategy (squash currently, per CLAUDE.md)
- The `auto-enable-auto-merge.yml` setting `--auto` flag (no method)
- The post-rewrite hook (`.husky/post-rewrite`) — runs after rebase to handle cleanup

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--never-force-push-without-lease` — pair: rebase requires `--force-with-lease`
- `ai-sdlc--behavioral-guardrail--rebase-before-push-mandate` — the proactive rebase rule
- `ai-sdlc--failure-mode-countermeasure--mechanical-vs-semantic-80-20-split` — the rebase-resolver

### Guards Pattern
Guards the bisect-friendly linear-history pattern. Reinforces the commit-discipline pattern.

### Based On Assumption
Linear history is more debuggable than merge-commit-laden history. The rebase cost is paid by the agent; the linear-history benefit is paid back to the operator on every bisect.

## Effectiveness

### Evidence of Effectiveness
- Multi-layer enforcement (block, prompt, structural).
- Explicit "Keep linear history" framing in CLAUDE.md.
- The merge-queue's strategy enforces linearity even if the per-PR rebase fails.

### Potential Weaknesses
- `git merge*` glob doesn't catch `gh pr merge --merge` (the GitHub-side merge method); the framework relies on the queue setting to enforce.
- A rebase that fails forces force-push, which is risky in parallel runs.

### Comparable Approaches
Standard rebase-first pattern. AI-SDLC's distinction is the *multi-layer* enforcement combining client-side (hook + prompt) and server-side (queue strategy).

## Theory Linkage

Supports **error-theory** in the architectural direction: post-hoc debuggability (bisect) is a load-bearing operator capability worth defending. Supports **quality-theory** at the outcome-correct level: success is "bisect works" not "branch is up to date."
