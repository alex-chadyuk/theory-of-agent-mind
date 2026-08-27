# Assumption: Linear History via Rebase Is the Correct VCS Discipline

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Git Flow" section
- **Quote**:
> - **Always rebase** feature branches onto main; never merge main in.
> - Update branch: `git fetch origin && git rebase origin/main`, then `git push --force-with-lease`.
> - Never `gh api pulls/N/update-branch` with merge method. Keep linear history.

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 38-40 — entire "Why rebase-before-push is mandatory" essay
> In an autonomous-loop / parallel-execution environment, `main` moves while your task runs. If you push a branch that was current at start-of-task but stale at end-of-task, the PR opens BEHIND `main`… **Cost per occurrence: 2x CI cycles + manual operator action + delay before merge.**

- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md` — entire agent dedicated to rebase mechanics.

- **File**: `ai-sdlc/CLAUDE.md`, PR section — merge-queue ruleset on `main` enforces strategy (SQUASH currently, but framework is queue-strategy-agnostic).

## The Assumption

The framework holds linear-history-via-rebase as a hard workflow requirement: no merge commits on feature branches, no `git merge main`, no `gh api pulls/N/update-branch` with merge method. The agent's rebase-before-push is *mandatory* and the framework provides a dedicated subagent (`rebase-resolver`) plus a deterministic CI workflow (`auto-rebase.yml`) to keep PRs current. The rebase discipline is treated as load-bearing for the framework's economic claims about CI cost.

## Why This Is an Assumption

The alternative — "merge main into feature branches; let history be messy" — is mainstream in many teams. AI-SDLC explicitly rejects it. The framework's reasoning ("2x CI cycles + manual operator action + delay before merge") frames the choice as an economic one: rebases are cheap, late-discovered conflicts are expensive, and a non-linear history doubles CI spend. This is `hard-requirement` because the agent prompts include detailed "WRONG behavior — skip rebase, push behind" anti-pattern blocks and the merge-queue ruleset enforces it cryptographically. It is an assumption because the cost-asymmetry claim ("2x CI cycles") depends on the autonomous-loop pattern being the dominant usage mode — for a single-developer shop, the asymmetry is much smaller.

## Implications

- A dedicated `rebase-resolver` subagent exists with mechanical/semantic conflict-classification rules.
- `auto-rebase.yml` workflow keeps PRs rebased automatically.
- The developer's Definition of Done explicitly lists rebase as item 2 of 4 — pre-push, every time, unconditionally.
- `--force-with-lease` is the *only* permitted force-push variant (rebase changes the SHA, but plain `--force` would clobber co-pushers).
- Mechanical conflict-resolution rules (CHANGELOG `Unreleased` concatenation, test additions to the same describe block, prettier drift) are framework-canonical — they ARE the rebase contract.

## Dependencies and Conflicts

### Depends On
- Operators tolerating force-push-with-lease semantics on feature branches.
- The merge-queue strategy on `main` accepting rebased PRs.
- Mechanical conflict-classifier reliability (`ai-sdlc--agent-capability--agents-can-classify-conflict-mechanical-vs-semantic`).

### Conflicts With
- Teams that lock down force-push for compliance reasons.
- Frameworks that allow merge commits as the default integration pattern.

### Related Patterns
- Always-rebase / never-merge pattern.
- Force-with-lease-only pattern (no `--force`).
- Rebase-as-first-class-deliverable pattern in `developer.md` Definition of Done.

### Related Interceptions
- `auto-rebase.yml` CI workflow rebases PRs that fall behind main.
- `rebase-resolver` agent handles mechanical conflicts that would otherwise require operator intervention.
- The `blockedActions` list contains `git push --force*` to block plain force-push (carve-out for `--force-with-lease` is implicit — the agent-role.yaml pattern is `git push --force*` which DOES match `--force-with-lease` … but the developer/execute prompts explicitly carve it out as "the ONLY force-push variant permitted").

### Theory Linkage
Linked to the **quality theory** — linear history is process-correct quality (no merge commits, no messy bisect surfaces). Linked to the **economic theory** (cost-quality-tradeoff): the framework treats every avoided CI cycle as a positive cost, and rebases are the cheapest way to achieve that.
