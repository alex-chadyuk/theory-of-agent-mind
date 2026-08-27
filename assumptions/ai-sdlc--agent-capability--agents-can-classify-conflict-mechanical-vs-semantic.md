# Assumption: Agents Can Reliably Classify Conflicts as Mechanical or Semantic

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`
- **Lines**: 18-23, 95-244
- **Quote**:
> You are an AI-SDLC rebase-resolver subagent. Your job is to rebase a PR's worktree onto the latest `origin/main`, resolve the mechanical 80% of conflicts that don't need human judgment, and escalate the architectural 20% that do.

And further:

> ### Rule 3 — Code additions, non-overlapping line ranges
> …
> **Resolution: KEEP BOTH** when the additions are textually independent.
> **ESCALATE** when the additions touch the same logical block (e.g. both add a case to the same switch with the same case label, or both add a field to the same object literal). The cheap heuristic: if the two additions share an identifier on a non-comment line, escalate.

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 42-60 — encodes the same mechanical/semantic split for the developer's rebase step:
> When in doubt: **escalate.** A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression that may not surface until someone else hits a runtime bug.

## The Assumption

The framework assumes an LLM agent can reliably distinguish two classes of merge conflict — *mechanical* (multiple branches independently touched the same merge surface in non-overlapping ways: CHANGELOG bullets, test additions, prettier drift) and *semantic* (both sides modified the same function body / schema field / test assertion with different intent) — and apply rule-based auto-resolution to the first class while escalating the second. The mechanical/semantic split is given as a fixed taxonomy with named rules (Rules 1-5) plus named escalations (Escalations 1-4).

## Why This Is an Assumption

The alternative is to treat all conflicts as escalation cases (waste operator time on mechanical drift) or all as mechanical (silent regressions). AI-SDLC bets that the boundary between the two classes is operationalisable as a small ruleset that an LLM can follow correctly enough to delete ~80% of operator rebase-mediation work. The "cheap heuristic" language ("if the two additions share an identifier on a non-comment line, escalate") is interesting: it shows the framework knows the LLM can't reason about *semantics* and provides a syntactic proxy. The provenance log (the AISDLC-101/88/100.1 batch where "the orchestrator did 6+ manual rebase + conflict-resolution rounds across PRs #113, #114, #115") is offered as evidence the work is delegable; the assumption is that an agent given the same rules will produce the same results.

## Implications

- The `rebase-resolver` subagent exists at all — it's the operationalisation of this assumption.
- A 3-attempt iteration cap bounds the cost when the mechanical/semantic classifier fails to converge (Escalation 4: "iteration-cap-exceeded: 3 rebase attempts could not converge").
- The framework explicitly biases the LLM toward escalation: "When in doubt: escalate. A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression." This signals the framework already knows the classifier is noisy and tunes the error trade-off toward false-negatives (escalate) over false-positives (auto-resolve wrong).
- `developer.md` carries the same split for the implementation arc's rebase-before-push step — the same assumption applies in two places.

## Dependencies and Conflicts

### Depends On
- `ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history` — the rule list works only if the LLM follows it.
- The conflict taxonomy being stable (no novel conflict classes emerging that the rule list doesn't cover).

### Conflicts With
- `claude-code--llm-behavior--llms-are-bad-at-verification` — verifying "is this a semantic conflict?" is a verification task; if LLMs are bad at verification, this classifier is fragile.
- BMAD's "agents-skip-steps-and-premature-complete" — the same biases that produce skipped steps would push toward auto-resolving semantic conflicts.

### Related Patterns
- Mechanical-80 / Semantic-20 split as a canonical AI-SDLC pattern (also visible in developer.md's rebase guidance).
- Escalation-biased classification (when in doubt → escalate).

### Related Interceptions
- The 3-attempt iteration cap in `rebase-resolver.md` is the structural backstop.
- The "When in doubt: escalate" rule is a thought interception that redirects ambiguous classification toward the safe path.

### Theory Linkage
Linked to the **quality theory**: the framework's notion of "correct rebase" is process-correct (followed the rule list) AND outcome-correct (escalated when intent was unclear). Linked to the **autonomy theory**: this is a graduated-autonomy carve-out — agents get to resolve mechanical conflicts unsupervised, but semantic conflicts always escalate to the operator.
