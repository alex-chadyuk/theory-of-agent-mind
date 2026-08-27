# Assumption: Only Humans May Merge PRs — Agents Never Merge

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "PRs" section
- **Quote**:
> - **Never merge PRs** — only humans merge.
> - **Never close** issues or PRs. **Never force-push to main/master.**

### Supporting Evidence
- **File**: `ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md`, Lines 10-11
> 1. **NEVER merge any pull request.** Do not run `gh pr merge`, `git merge` into main, or any merge operation. Only create or update PRs. The human merges.

- **File**: `.ai-sdlc/agent-role.yaml`, blockedActions
> - 'gh pr merge*'
> - 'git merge*'

- **File**: `ai-sdlc-plugin/hooks/permission-check.js` — second-layer deny on `gh pr merge*` permission requests.

- **File**: `ai-sdlc-plugin/hooks/enforce-blocked-actions.js` — first-layer deny at PreToolUse.

- Note from CLAUDE.md "PRs" section: `auto-enable-auto-merge.yml` setting `--auto` "is NOT merging" — the framework draws a careful semantic line.

## The Assumption

AI-SDLC holds, as a hard architectural rule, that **only humans merge PRs**. No agent — no main session, no subagent, no hook, no orchestrator — may execute `gh pr merge` or `git merge`. The rule is enforced via at least four independent surfaces: (a) `agent-role.yaml` blockedActions, (b) PreToolUse deny hook, (c) PermissionRequest deny hook, (d) SKILL/prompt prose. The framework explicitly *carves out* "setting `--auto` on a PR" as a distinct action: that's the framework telling GitHub to merge when conditions pass, not the agent merging.

## Why This Is an Assumption

The alternative — "agents can merge if reviewers approve" — was explicitly rejected. The framework's reason is implicit in the architecture: even with three reviewer attestations + DSSE envelope verification + a rollup CI gate, the framework still preserves the human as the *only* authorised merger. This is `hard-requirement` because four independent enforcement layers exist. The framework's bet: regardless of how well the verification stack performs, **merging is a final commitment that the operator must own**. The carve-out for `--auto` shows the framework also wants the human bottleneck reduced — but not eliminated. The semantic distinction ("Setting `--auto` is NOT merging") is doing real work: it preserves the rule while removing the routine click.

## Implications

- Four independent enforcement layers exist for the merge prohibition: blockedActions, PreToolUse, PermissionRequest, prompt prose.
- Auto-merge is set by `auto-enable-auto-merge.yml` (a CI workflow), not by an agent — the agent declares the PR ready, GitHub's queue handles the merge.
- The DSSE attestation envelope is the framework's structural commitment that "merge approval can be delegated to verifiers, but the merge *act* stays human."
- Failed-merge recovery is an operator concern — if `--auto` doesn't fire (gate fails), the operator decides what to do.
- The dual `permission-check.js` + `enforce-blocked-actions.js` defence ensures the operator is never even prompted ("a second deny layer specifically so the user is never even prompted").

## Dependencies and Conflicts

### Depends On
- GitHub's `--auto` semantics being trustworthy (the merge happens when queue conditions pass, not when the flag is set).
- The merge-queue ruleset on `main` enforcing strategy correctly.

### Conflicts With
- Frameworks that allow agents to merge on green CI.
- Earlier AI-SDLC iterations that may have permitted agent-driven merges (no evidence in the current source).

### Related Patterns
- Multi-layer-enforcement pattern (four independent layers).
- Semantic-carve-out pattern (`--auto` is not merging).
- Humans-as-final-arbiter pattern.

### Related Interceptions
- `enforce-blocked-actions.js` denies `gh pr merge*` at PreToolUse.
- `permission-check.js` denies the same at PermissionRequest (so the user is never prompted).
- Verbatim rule in 6+ prompts and CLAUDE.md.

### Theory Linkage
Linked to the **autonomy theory**: this is AI-SDLC's most rigid autonomy boundary — even an idealised agent operating in graduated-autonomy mode cannot merge. Linked to the **compliance theory**: the framework is willing to spend many enforcement layers to preserve a single rule, signalling its load-bearing role in the trust model.
