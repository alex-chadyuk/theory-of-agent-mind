# Pattern: Escalate-on-Doubt Default

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 60
- **Quote**:
> When in doubt: **escalate.** A reported semantic conflict is recoverable; a wrong auto-resolve is a silent regression that may not surface until someone else hits a runtime bug.

### Additional Occurrences

**Refinement reviewer** (`agents/refinement-reviewer.md` lines 79-81):
> If you genuinely cannot decide (the body is ambiguous or you lack context), return `verdict: "fail"` with `confidence: "low"` — the orchestrator reads `low` confidence as "escalate to human triager" per RFC §5.5 / Q4.

**Rebase-resolver** (`agents/rebase-resolver.md` lines 180-183):
> ## Escalation cases — the 20% you DON'T resolve
>
> For any of the four cases below, do NOT attempt a fix. Stop the rebase (`git rebase --abort` if needed), do NOT push, and return the structured JSON shape with `outcome: 'escalated'` and a clear `escalationReason`.

**Code reviewer epistemology** (review-policy.md Golden Rule):
> **When in doubt, approve with a suggestion — do not request changes.**

(Note: review-side doubt resolution is "approve with a suggestion" not "escalate" — because the reviewer's "doubt" surfaces in the noisy-finding direction; the developer's "doubt" surfaces in the wrong-action direction. Same epistemology, different defaults per role.)

**Iteration cap exhaustion** (`agents/rebase-resolver.md` Escalation 4): even mechanical cases escalate when they can't converge.

## Pattern Description

When the agent encounters ambiguity — a conflict that doesn't match a named mechanical pattern, a DoR gate it can't confidently judge, a PR that exceeded the review-iteration cap — the framework's default is **escalate, not guess**. The pattern has three variants by role:

| Role | Doubt direction | Default |
|------|-----------------|---------|
| Developer | "Should I auto-resolve this conflict?" | Escalate with `outcome: escalated` |
| Rebase-resolver | "Is this a mechanical Rule 1-4 case?" | Escalate when heuristic fails |
| Refinement-reviewer | "Should this gate pass?" | `fail` + `confidence: low` (escalates to human triager) |
| Code/test/security reviewer | "Should I flag this?" | Approve with a suggestion (don't request changes) |

The asymmetry is intentional:
- For implementers, escalation = "I won't proceed" → operator sees the issue
- For reviewers, escalation = "request changes" which costs operator attention → so reviewers default to "approve with a suggestion" to minimise false-positive cost

The pattern is paired with **named escalation reasons** so the operator knows *why* the agent escalated (not just *that* it escalated). Each agent has a small enum of reasons (`modify-vs-delete`, `semantic-conflict`, `verification-failed`, `iteration-cap-exceeded`, `low-confidence`).

## Underlying Theory

The framework's belief: **the asymmetric cost of wrong-action vs. correct-escalation makes escalation the safe default.** Three motivating ideas:

1. **Cost asymmetry**: a wrong auto-resolve ships a silent regression that may surface in production. An escalation costs operator attention (minutes). The cost of the regression dominates by orders of magnitude.

2. **Recoverability**: an escalation is recoverable — the operator can decide to resolve manually. A wrong auto-resolve is irrecoverable in the limit (the silent regression may not surface until a customer hits it).

3. **Calibration trust**: the framework's epistemology depends on agents being **honest about uncertainty**. An agent that guesses confidently when uncertain erodes the framework's ability to trust agent claims at all. The escalate-on-doubt default keeps the trust intact.

The reviewer asymmetry ("approve with a suggestion" vs. "request changes") reflects a calibration: reviewer false positives are costly (operator must triage) but not silent regressions, so the cost-asymmetry favours the reviewer being lenient. The developer asymmetry runs the other direction because a wrong auto-resolve IS a silent regression.

## Mechanism

### Structure

```
For developer / rebase-resolver / refinement-reviewer:
  If named pattern matches → apply pattern
  Else if escalation case matches → escalate with named reason
  Else (heuristic-ambiguous):
    DEFAULT: escalate (preserve partial state, return outcome: escalated)
    Operator owns recovery

For code / test / security reviewers:
  If clear violation with concrete failureScenario → flag as critical/major
  Else if uncertain → approve with a suggestion (don't request changes)
  Golden Rule: prefer false-negative over false-positive
```

### Enforcement

- "When in doubt: escalate" appears as a literal rule in developer.md
- Each agent has a small enum of named escalation reasons
- `low` confidence in refinement-reviewer routes to human triager (RFC §5.5 / Q4)
- The reviewer "Golden Rule" appears in review-policy.md and is injected into reviewer prompts
- The escalation envelope shape is documented in each agent's return schema
- The iteration cap pattern (3 attempts, then escalate) is the structural enforcement for oscillating cases

### Variations

- **Developer**: escalate via `outcome: escalated` JSON envelope
- **Rebase-resolver**: 4 named escalation reasons + iteration cap
- **Refinement-reviewer**: `verdict: fail` + `confidence: low` triggers human triager
- **Reviewers**: "approve with suggestion" instead of "request changes"
- **Orchestrator playbook**: budget exhaustion → `needs-human-attention` PR label

## Cross-References

### Relies On Assumptions
- The cost of a wrong auto-resolve > the cost of an unnecessary escalation
- Agents can honestly report their uncertainty
- Operators can resolve escalations cheaply when given the preserved state
- The reviewer cost-asymmetry (approve > request-changes) is real

### Protected By Interceptions
- Named escalation reasons prevent "escalated for some reason" non-actionable output
- The `validate-agent-output.ts` rejects malformed escalation envelopes
- The 3-attempt iteration cap forces escalation when patterns oscillate
- `needs-human-attention` PR labels are GitHub-visible flags

### Composes With Patterns
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` (the escalation half)
- `ai-sdlc--behavioral--three-attempt-iteration-cap`
- `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` (the reviewer-side calibration)
- `ai-sdlc--organizational--needs-human-attention-as-graceful-exit`

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--halt-condition-escalation.md` — escalate-on-halt; AI-SDLC's pattern is more granular per role
- **PRD-Taskmaster** `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints.md` — escalate at checkpoint cadence
- **Claude Code** `claude-code--behavioral--scope-matched-escalation.md` — analogous, applied at user-intent boundaries
- **Spec Kit** has no explicit escalation pattern
- AI-SDLC's escalate-on-doubt with role-asymmetric defaults is the most refined version in the analyzed KB

### Theory Linkage
Serves **autonomy-theory** (graduated-autonomy): escalation is the boundary where the agent's autonomy ends and the operator takes over. The cost-asymmetry argument explains *why* escalation is the right default. Also serves **error-theory** (psychological + architectural hybrid): the pattern names motivated reasoning ("I think I can auto-resolve this") as a predictable failure and engineers escalation as the structural defence.

## Economic Attributes
- **Cost Tier**: medium (escalation costs operator attention; one escalation per uncertain case)
- **When to Skip**: never — escalation is the default when no named pattern matches
- **Tradeoff**: gains silent-regression defence at the cost of over-escalation (false positives), explicitly accepted by the framework
