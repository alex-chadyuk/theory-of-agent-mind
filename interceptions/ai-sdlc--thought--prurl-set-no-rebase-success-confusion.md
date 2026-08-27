# Interception: Skip-Rebase Red-Flag Block (Developer Agent)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Implicit rebase optionality — agent reasons "main probably hasn't moved since I started, so I don't need to fetch+rebase" and skips the step, opening a PR behind main
- **Delivery Mechanism**: prompt-text (developer.md "Why rebase-before-push is mandatory" essay)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 38-40
- **Quote**:
> ### Why rebase-before-push is mandatory
> In an autonomous-loop / parallel-execution environment, `main` moves while your task runs. If you push a branch that was current at start-of-task but stale at end-of-task, the PR opens BEHIND `main`, GitHub auto-merge cannot proceed without a rebase... **Cost per occurrence: 2x CI cycles + manual operator action + delay before merge.** Multiplied across the autonomous-loop pattern, this is a real waste. The fix is unconditional: **fetch + rebase before every push, every time, even if you "just" started the task moments ago.** ... `git fetch origin main && git rebase origin/main` is not a reactive cleanup step after a conflict surfaces — it is a proactive precondition of every push.

## The Interception

### Trigger
The reasoning step "main probably hasn't moved" or "I don't need to rebase because my task was short." The trigger is the *conditional* framing of the rebase — treating it as a reactive cleanup rather than a precondition.

### Redirect
Re-frame the rebase as *unconditional* and *proactive*. The redirect specifies the exact commands (`git fetch origin main && git rebase origin/main`) and the exact framing ("proactive precondition of every push, every time, even if you 'just' started the task moments ago").

### Mechanism
Explanatory essay inline in `developer.md` — quantifies the cost per occurrence (2x CI cycles + manual operator action + delay) so the agent can compute the expected loss of skipping. The essay also cites a `feedback_pull_main_proactively.md` user-memory note as the source of the rule.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent finishes its work quickly, reasons that main "probably" hasn't moved, pushes without rebase. The PR opens behind main. Auto-merge fails. Operator rebases manually or waits for a follow-up commit. CI runs twice. The autonomous loop pays the cost on every fast task.

### How Common Is This Failure
The framework's user-memory note `feedback_pull_main_proactively.md` documents this as a recurring failure observed in real operator interaction. Multiplied across an autonomous loop where many tasks complete quickly, the expected cost is high.

### Model Specificity
General LLM short-circuit-evaluation tendency: "if condition X is unlikely, skip the action." Without the explicit "every time, even if" framing, the LLM optimises for the typical case rather than the worst case.

## Layering

### Layer Depth
First-order interception against a specific skip-reasoning thought. Meta-layered with:
- The structural backstop: pushing without rebase produces a PR behind main, which `auto-enable-auto-merge.yml` cannot complete.
- The pre-push hook chain (coverage → task-move → attestation-sign): doesn't directly check rebase, but force-pushes carry `--force-with-lease` which fails if remote moved, surfacing the conflict.

### Related Interceptions
- `ai-sdlc--thought--prurl-set-equals-success` — the partner thought about surface success
- `ai-sdlc--thought--my-role-ends-at-commit` — the partner thought about premature termination
- `ai-sdlc--behavioral-guardrail--rebase-before-push-mandate` — the hard rule

### Guards Pattern
Guards the rebase-before-push pattern. Reinforces the proactive precondition framing (the agent must rebase BEFORE the conflict surfaces, not reactively).

### Based On Assumption
LLMs default to conditional optimisation ("if main hasn't moved, why rebase?"). Framework refuses the conditional framing and demands the unconditional rule, paying the (cheap) cost of an unnecessary fetch every time to avoid the (expensive) cost of a behind-main PR.

## Effectiveness

### Evidence of Effectiveness
- Cost quantified: 2x CI cycles + manual operator action.
- Provenance: `feedback_pull_main_proactively.md` user-memory note cited.
- Reinforced across `developer.md`, `rebase-resolver.md`, and `CLAUDE.md` (Always rebase).

### Potential Weaknesses
- The interception is verbal; an agent under context pressure can still skip.
- "Every time" is interpreted as "before every push" — but if the agent batches multiple commits then pushes once, the rebase still happens once, which is correct.
- Doesn't directly prevent the agent from pushing to a stale branch if it didn't fetch — relies on the explicit command list to enforce.

### Comparable Approaches
Most frameworks treat rebase as conditional ("rebase if behind"). AI-SDLC is distinctive in making it unconditional and explaining the economic reasoning.

## Theory Linkage

Supports **quality-theory** in the outcome-correct direction: success is "PR merges cleanly via auto-merge" not "code committed." Supports **error-theory**: agent failures include conditional-optimisation reasoning, which must be intercepted at the prompt layer to enforce unconditional rules.
