# Pattern: Anti-Rationalization Pre-Rebuttal

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: self-interrogation (with metacognition component)
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 36, 199-203
- **Quote**:
> If you find yourself thinking "my role ends at commit, the orchestrator handles push + PR" — that thought is **wrong** and is the exact failure mode this prompt was rewritten to eliminate. Rebase the branch. Push the branch. Open the PR **as a draft** (`--draft`). Capture the URL.
>
> > **If you returned without `prUrl`, you have failed the task.** Re-read the Definition of Done section at the top of this prompt and execute the push + `gh pr create` you skipped. The fact that the diff is committed locally is irrelevant if no one can review or merge it.

### Additional Occurrences

**Rebase agent on auto-resolve** (`agents/rebase-resolver.md` lines 60-61):
> When in doubt: **escalate.** A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression that may not surface until someone else hits a runtime bug.

**Developer prompt wrong-behavior examples** (`agents/developer.md` lines 84-110): three explicit anti-examples (skip rebase, commit-only, auto-resolved semantic conflict) each annotated with provenance ("WRONG behavior — commit landed but no push (do NOT repeat — observed in AISDLC-160, 161, 162)").

**Rebase-resolver rationale** (`agents/rebase-resolver.md` lines 26-32):
> Surfaced 2026-05-01 during the AISDLC-101 + AISDLC-88 + AISDLC-100.1 batch: the orchestrator did 6+ manual rebase + conflict-resolution rounds across PRs #113, #114, #115. AISDLC-88's PR #115 alone needed three rebase rounds (CHANGELOG → modify-vs-delete → prettier-drift CI failure). All mechanical, all delegable. This subagent automates the mechanical work and escalates the rest.

**Step 10 self-rebuttal** (`commands/execute.md` line 776):
> If you find yourself re-adding that call, stop: you'll end up with two attestations …

**Execute Step 0.5 anti-pattern** (`commands/execute.md` line 43):
> If you find yourself trying to write `.worktrees/.active-task` at the project root, stop — that's the wrong path and would race with parallel runs.

**The "If you find yourself…" idiom** appears across the plugin commands and SKILL files — it is the framework's signature phrase for pre-rebuttal.

## Pattern Description

For every load-bearing instruction, the framework anticipates the LLM's most likely rationalisation away from the rule and pre-rebuts it in second-person addressed directly to the agent. The rebuttal:

1. **Names the rationalisation verbatim** ("If you find yourself thinking 'my role ends at commit'…")
2. **Indicts the rationalisation** ("that thought is **wrong**")
3. **Attributes provenance** ("…is the exact failure mode this prompt was rewritten to eliminate" — often with task ID: "observed in AISDLC-160, 161, 162")
4. **Repeats the correct action imperatively** ("Rebase the branch. Push the branch. Open the PR as a draft.")
5. **States the cost of the rationalisation** ("the diff is committed locally is irrelevant if no one can review or merge it" / "2x CI cycles + manual operator action")

The pattern is dense throughout developer.md, execute.md, rebase-resolver.md, and the SKILL — each load-bearing rule has at least one paired pre-rebuttal. The framework treats LLM rationalisation as a predictable, named adversary, not an unbounded surprise.

## Underlying Theory

The framework's belief: **LLMs are vulnerable to motivated reasoning when an instruction can be plausibly relaxed.** "My role ends at commit" is not a wild guess — it is a coherent (wrong) interpretation the LLM can construct from the prompt context. Without pre-rebuttal, the LLM can:

- Stop early ("I committed; rebase is for the orchestrator")
- Auto-resolve semantic conflicts ("the resolution looks reasonable")
- Use `git add -A` ("everything is in scope")
- Use `git push --force` ("force-with-lease isn't strict enough")
- Sycophantically agree with reviewer findings without verifying ("the reviewer would know")

Each pre-rebuttal **forecloses one specific rationalisation by naming it**. The naming is itself the mechanism: once "my role ends at commit" appears in the prompt as the named wrong thought, the LLM's monitor for that thought is sharper.

This pattern is the framework's response to the **agent-adversarial** threat model: the agent is modeled as a predictable antagonist to its own goals when uncertainty creates relaxation opportunities. The pre-rebuttal converts those opportunities into trigger phrases the LLM is conditioned against.

## Mechanism

### Structure

For each load-bearing rule R, the prompt contains:

```
[RULE R stated imperatively]

If you find yourself thinking "<predicted rationalisation>" — that thought is
**wrong** and is the exact failure mode this prompt was rewritten to eliminate.
[Imperative restatement of R]. [Cost of violating R].

[Optional: WRONG behavior example annotated with provenance task IDs]
```

The pattern is deliberately repetitive: the rebuttal appears alongside the rule, not in a separate "FAQ" section.

### Enforcement

- The "If you find yourself…" idiom is the recognisable surface; once the agent encounters the phrase, the rebuttal pattern is primed
- WRONG-behavior code blocks are formatted distinctly from CORRECT-behavior so the agent can pattern-match the difference
- Provenance attribution (AISDLC-160/161/162, PR #113-115) ties the rebuttal to specific past failures, making it mentally vivid
- The cost statement gives the agent a concrete "why this matters" rather than a moral imperative

### Variations

- **Hard rule with pre-rebuttal**: developer.md "my role ends at commit"
- **Soft caution with pre-rebuttal**: execute.md "If you find yourself re-adding that call, stop"
- **Anti-example with provenance**: developer.md WRONG behavior blocks with `(do NOT repeat — observed in AISDLC-160, 161, 162)`
- **Tie-breaker for ambiguity**: rebase-resolver.md "When in doubt: **escalate**. A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression"

## Cross-References

### Relies On Assumptions
- LLMs are susceptible to motivated reasoning when rules can be plausibly relaxed
- Named-rationalisation prompts are more effective than unnamed rules
- Provenance attribution (specific task IDs, observed PRs) increases mental vividness
- Repeating the correct action after the rebuttal is more reliable than only stating the rule once

### Protected By Interceptions
- The `validate-agent-output.ts` rejection of malformed returns catches cases the pre-rebuttal failed
- The PreToolUse hook (`enforce-blocked-actions.sh`) blocks the actions the pre-rebuttal warns about (regex deny)
- The husky pre-push gates catch verification skips even when the agent rationalised past them

### Composes With Patterns
- `ai-sdlc--cognitive--goal-backward-definition-of-done`
- `ai-sdlc--behavioral--escalate-on-doubt-default`
- `ai-sdlc--behavioral--three-attempt-iteration-cap`
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology`

### Instances Across Frameworks
- **Claude Code** `claude-code--cognitive--self-indictment-metacognition.md` — names this as "self-indictment framing"; AI-SDLC's pattern is the same family, applied at every load-bearing rule rather than via a single second-person enumeration
- **BMAD** `bmad--cognitive--anti-bias-protocol.md` — addresses adjacent failure modes (reviewer bias) but with a different mechanism (multi-perspective roundtable)
- **Superpowers** uses authority + persuasion-based language; AI-SDLC's pre-rebuttal is more structural-because-named-and-numbered

### Theory Linkage
Serves **compliance-theory** (persuasion + structure hybrid): the rebuttal is persuasive (named thoughts, cost framing, provenance) but is anchored to structural enforcement (JSON validator, blocked-actions hook, pre-push gates). Also serves **error-theory** (psychological side): the framework treats LLM rationalisation as a predictable failure surface and engineers against it directly.
