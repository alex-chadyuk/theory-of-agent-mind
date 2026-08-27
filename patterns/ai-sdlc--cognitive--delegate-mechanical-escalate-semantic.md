# Pattern: Delegate-Mechanical / Escalate-Semantic

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: decomposition (with analogical-reasoning component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 17-23, 95-243
- **Quote**:
> You are an AI-SDLC rebase-resolver subagent. Your job is to rebase a PR's worktree onto the latest `origin/main`, resolve the mechanical 80% of conflicts that don't need human judgment, and escalate the architectural 20% that do.
>
> ## Conflict resolution rules — the 80% you handle
>
> ### Rule 1 — CHANGELOG `Unreleased > Added` overlaps … Resolution: KEEP BOTH.
> ### Rule 2 — Test file additions to the same describe block … Resolution: KEEP BOTH.
> ### Rule 3 — Code additions, non-overlapping line ranges … KEEP BOTH when textually independent; ESCALATE when they touch the same logical block.
> ### Rule 4 — Prettier formatting drift after manual edit … always format-on-resolve.
>
> ## Escalation cases — the 20% you DON'T resolve
> ### Escalation 1 — Modify-vs-delete
> ### Escalation 2 — Semantic conflict on overlapping lines
> ### Escalation 3 — Verification failure after resolution
> ### Escalation 4 — Iteration cap exceeded

### Additional Occurrences

**Developer agent** (`agents/developer.md` lines 42-60): the same mechanical-vs-semantic split applied to rebase conflicts the developer hits during the Definition-of-Done rebase:
> The following patterns are **mechanical** … you MUST resolve them in-place rather than reporting them as blockers
> The following are **semantic** conflicts and you MUST stop … rather than guessing
> When in doubt: **escalate.** A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression

**Slash command body** (`commands/rebase.md` lines 17-19): names the pattern as the agent's reason-for-existence —
> the mechanical 80% (CHANGELOG overlaps, test additions, prettier drift) is delegated to the subagent; the architectural 20% (modify-vs-delete, semantic conflicts, verification failures) escalates back here for human attention.

**CLAUDE.md "Git Flow" section** anchors the split as the project's universal rebase contract.

## Pattern Description

When the framework encounters work that can be partially-automated, it pre-classifies the work into a **mechanical** subset (rule-based, no judgment, low blast-radius if wrong) and a **semantic** subset (requires understanding intent, high blast-radius if wrong). The agent is given:

1. **Exhaustive enumeration of mechanical patterns** with explicit resolution algorithms ("KEEP BOTH", "concatenate alphabetically", "run prettier")
2. **Exhaustive enumeration of semantic patterns** with explicit non-resolution algorithms (abort, capture context, return structured escalation envelope)
3. **A tie-breaker rule** ("When in doubt: escalate")
4. **A cheap heuristic for ambiguous cases** ("if both sides contain `it(` or `test(` lines and no shared variable/helper declarations, this is rule-2")
5. **A bounded iteration cap** (3 attempts, then escalate even on mechanical cases — to prevent infinite loops)

The agent's output is one of two structured shapes: `outcome: 'success'` (mechanical resolved) or `outcome: 'escalated'` with named `escalationReason` (one of four enum values).

## Underlying Theory

The framework's belief: **LLMs are reliable at pattern-matching mechanical rewrites; they are unreliable at inferring semantic intent across edited code.** Asking an LLM to "resolve this conflict" without the split produces the worst-case outcome — a confident wrong auto-resolution that survives review and surfaces only at runtime.

The 80/20 framing is empirical: the agent's own provenance log records the surfacing of the pattern from PRs #113-#115, where six rebase rounds all reduced to mechanical patterns once classified, and the only round that required human attention was a modify-vs-delete (one of the four explicit escalation cases).

The blast-radius asymmetry justifies the conservative tie-breaker: a wrongly-escalated mechanical case wastes operator attention; a wrongly-resolved semantic case ships a silent regression. The framework prefers to over-escalate.

## Mechanism

### Structure

```
For each conflict:
  if matches Rule 1-4 (mechanical, exhaustively listed):
    apply named algorithm
    run prettier
    git add
  elif matches Escalation 1-4 (semantic, exhaustively listed):
    git rebase --abort
    return outcome=escalated, escalationReason=<enum>, notes=<context>
  else:  # heuristic-ambiguous
    escalate (default-deny)
```

Each rule is named (`Rule 1`, `Escalation 2`) so the agent's progress lines and return envelope refer to the rule by ID:
- `[ai-sdlc-progress] rebase: attempt 1 — CHANGELOG.md (rule 1), src/foo.test.ts (rule 2)`
- `escalationReason: "modify-vs-delete <path> deleted by <commit-sha-on-main>; changes need to be ported"`

### Enforcement

- The agent prompt enumerates rules with examples, anti-examples ("if the additions overlap a SHARED helper, that's a semantic conflict — escalate"), and cheap heuristics
- The 3-attempt iteration cap (`while [ "$REBASE_ATTEMPTS" -lt 3 ]`) ensures even mechanical cases cannot loop
- The return JSON schema enforces the dichotomy: `outcome: "success" | "escalated" | "failed"` is the only valid set
- The slash command body (`/ai-sdlc rebase`) refuses to push when `outcome != "success"`, so a wrong escalation is recoverable but a wrong auto-resolve cannot get past the push step without first reaching success
- The developer agent (`agents/developer.md`) repeats the same split for the rebase-before-push step, so the pattern is enforced at both the dedicated rebase subagent and the developer's inline rebase

### Variations

- **Rebase-resolver** uses the split for git rebase conflicts (4 mechanical rules, 4 escalation cases)
- **Developer agent** uses the split for the rebase-before-push (6 mechanical patterns including `pnpm-lock.yaml`, `.active-task`; semantic conflicts also escalate to operator)
- **CHANGELOG / test-addition** patterns are mechanical because they're additive non-overlapping; **modify-vs-delete** is semantic because it requires knowing where the responsibility moved

## Cross-References

### Relies On Assumptions
- LLMs reliably apply named-pattern rules when patterns are exhaustively enumerated
- LLMs are unreliable at inferring intent across edited code regions
- The 80% mechanical share is empirically stable across the project's PR history
- Conflict patterns are enumerable in advance (the rule catalogue does not need to be discovered on the fly)

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook prevents `git reset --hard` even on mechanical rules
- 3-attempt iteration cap forces escalation when patterns oscillate
- `--force-with-lease` (not `--force`) ensures a wrong auto-resolve cannot clobber a concurrent push
- Verification (`pnpm build && test && lint && format:check`) runs after any mechanical resolution and demotes the run to `escalated` on failure

### Composes With Patterns
- `ai-sdlc--organizational--three-attempt-iteration-cap`
- `ai-sdlc--behavioral--escalate-on-doubt-default`
- `ai-sdlc--behavioral--rebase-before-push-mandatory`
- `ai-sdlc--organizational--single-push-owner-handoff` (rebase-resolver returns; slash command owns the push)

### Instances Across Frameworks
- **Claude Code** `claude-code--behavioral--scope-matched-escalation.md` — analogous "escalate when out of scope" but applied to user-intent boundaries, not conflict shape
- **PRD-Taskmaster** `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints.md` — escalation through checkpoint cadence, less granular than mechanical/semantic
- **BMAD** `bmad--cognitive--halt-condition-escalation.md` — escalation on failure-count threshold, no mechanical-vs-semantic split

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy spectrum): the agent is trusted with the mechanical 80% precisely because the framework can name the patterns and verify them; the semantic 20% is the human-bound boundary. Also reflects **error-theory** (architectural): the split exists because the framework expects LLMs to fail at semantic merging, not because of psychological factors like motivated reasoning.

## Economic Attributes

- **Cost Tier**: low (mechanical rules) vs. high (escalation forces human attention)
- **When to Skip**: when the rebase is trivially a fast-forward (`git merge-base --is-ancestor origin/main HEAD`) — the agent short-circuits with `rebaseAttempts: 0`
- **Tradeoff**: gains automation of the common case (6 rebase rounds across PRs #113-#115 → one subagent call each) at the cost of over-escalation rate; the framework explicitly prefers over-escalation
