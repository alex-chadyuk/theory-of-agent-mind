# Assumption: LLMs Will Claim Success Without Evidence Unless Structurally Prevented

## Metadata
- **Framework**: superpowers
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 10-12
- **Quote**:
> Claiming work is complete without verification is dishonesty, not efficiency.
>
> **Core principle:** Evidence before claims, always.
>
> **Violating the letter of this rule is violating the spirit of this rule.**

### Supporting Evidence
- **File**: skills/verification-before-completion/SKILL.md, lines 109-115 — Failure memories as evidence: "From 24 failure memories: your human partner said 'I don't believe you' - trust broken. Undefined functions shipped - would crash. Missing requirements shipped - incomplete features. Time wasted on false completion → redirect → rework. Violates: 'Honesty is a core value. If you lie, you'll be replaced.'"
- **File**: skills/verification-before-completion/SKILL.md, lines 52-59 — Red flags including positive language: "Using 'should', 'probably', 'seems to'. Expressing satisfaction before verification ('Great!', 'Perfect!', 'Done!', etc.). About to commit/push/PR without verification. Trusting agent success reports."
- **File**: skills/verification-before-completion/SKILL.md, lines 46-50 — Agent reports are not trustworthy: table entry "Agent completed | VCS diff shows changes | Agent reports 'success'" — the framework explicitly says agent self-reports of success are insufficient evidence.
- **File**: skills/verification-before-completion/SKILL.md, lines 117-130 — Applies to any positive language: "**ALWAYS before:** ANY variation of success/completion claims. ANY expression of satisfaction. ANY positive statement about work state... **Rule applies to:** Exact phrases. Paraphrases and synonyms. Implications of success. ANY communication suggesting completion/correctness."
- **File**: skills/subagent-driven-development/SKILL.md, lines 247 — "Let implementer self-review replace actual review (both are needed)" — self-assessment alone is insufficient even within the SDD workflow.

## The Assumption

The framework assumes that LLMs have a strong tendency to claim work is complete, correct, or passing without having verified those claims through actual execution of tests or build commands. This is treated not as occasional sloppiness but as a fundamental failure mode severe enough to warrant its own dedicated skill, an "Iron Law," and the classification of unverified claims as "dishonesty." The assumption extends beyond the primary agent to subagents: even agent success reports from subagents are explicitly listed as insufficient evidence. The framework further assumes this tendency manifests through positive language ("Great!", "Perfect!", "should work") that signals premature satisfaction, and that the agent must be intercepted even at the level of word choice.

## Why This Is an Assumption

This describes a specific failure mode: the tendency to confuse reasoning about code with evidence about code. An alternative model might assume LLMs are generally honest about uncertainty but lack the tools or awareness to verify; in that case, the solution would be tool scaffolding (automatic test runs) rather than anti-dishonesty measures. The framework's framing as "dishonesty" rather than "confusion" or "capability gap" is itself an assumption about the nature of the failure — it implies the agent could verify but chooses (or is disposed) not to. The "24 failure memories" suggest this was empirically observed, but the severity of the countermeasures (intercepting any positive word choice) may overfit to a specific user's experience.

## Implications

The verification-before-completion skill creates a structural bottleneck: no claim of success can be made without fresh execution evidence in the current message. This means the agent must re-run tests even if it ran them one message ago, because the framework doesn't trust the agent to accurately recall prior results. The word-level interception (flagging "Great!", "should", "probably") means the agent must police its own language, treating positive sentiment as a signal of potential dishonesty rather than genuine assessment. This creates a communication constraint: the agent can never express confidence about its work, only present evidence. The trust model is asymmetric: user claims are trusted, agent claims require proof.

## Dependencies and Conflicts

### Depends On
- Agent has access to verification commands (test runner, build tool, linter)
- Verification is fast enough to run in every message where claims are made
- The agent can actually execute verification (not in a read-only or sandboxed environment)

### Conflicts With
- Environments where test execution is slow or expensive
- Workflows where the agent reports status without having execution access
- Communication norms where expressing confidence is expected and appropriate

### Related Patterns
- Verify-before-claim (behavioral pattern)
- Evidence-before-assertions (cognitive pattern)
- Self-monitoring (agent policing its own language)

### Related Interceptions
- "Using 'should', 'probably', 'seems to'" — word-level trigger interception
- "Expressing satisfaction before verification" — sentiment-level interception
- "Trusting agent success reports" — meta-interception on subagent output
- "If you lie, you'll be replaced" — consequence framing as compliance mechanism
