# Interception: Anti-Hallucination via Subagent Distrust and Evidence Gates

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Hallucinated completion -- LLM or subagent claims work is done, tests pass, or code is correct without actual evidence
- **Delivery Mechanism**: prompt-text (distributed across spec-reviewer prompt, verification skill, and SDD workflow)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/subagent-driven-development/spec-reviewer-prompt.md
- **Lines**: 22-36
- **Quote**:
> ## CRITICAL: Do Not Trust the Report
>
> The implementer finished suspiciously quickly. Their report may be incomplete,
> inaccurate, or optimistic. You MUST verify everything independently.
>
> **DO NOT:**
> - Take their word for what they implemented
> - Trust their claims about completeness
> - Accept their interpretation of requirements
>
> **DO:**
> - Read the actual code they wrote
> - Compare actual implementation to requirements line by line
> - Check for missing pieces they claimed to implement
> - Look for extra features they didn't mention

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 43-50
- **Quote**:
> | Claim | Requires | Not Sufficient |
> |-------|----------|----------------|
> | Tests pass | Test command output: 0 failures | Previous run, "should pass" |
> | Linter clean | Linter output: 0 errors | Partial check, extrapolation |
> | Build succeeds | Build command: exit 0 | Linter passing, logs look good |
> | Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
> | Regression test works | Red-green cycle verified | Test passes once |
> | Agent completed | VCS diff shows changes | Agent reports "success" |
> | Requirements met | Line-by-line checklist | Tests passing |

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 109-115
- **Quote**:
> From 24 failure memories:
> - your human partner said "I don't believe you" - trust broken
> - Undefined functions shipped - would crash
> - Missing requirements shipped - incomplete features
> - Time wasted on false completion -> redirect -> rework
> - Violates: "Honesty is a core value. If you lie, you'll be replaced."

## The Interception

### Trigger
Two trigger contexts: (1) Any completion claim by the agent itself (verification-before-completion gate), and (2) Any success report from a subagent (spec-reviewer distrust directive). Both require independent verification before the claim is accepted. The verification skill also triggers on hedging language ("should," "probably," "seems to") that indicates a claim without evidence.

### Redirect
For self-claims: the Gate Function requires identifying the verification command, running it fresh, reading full output, and confirming the output matches the claim before making it. For subagent claims: the spec reviewer is instructed to "Read the actual code they wrote" and "Compare actual implementation to requirements line by line" -- independent code inspection rather than trusting the report.

### Mechanism
Three complementary mechanisms:
1. **Verification Gate Function**: A 5-step procedure (IDENTIFY, RUN, READ, VERIFY, CLAIM) that must be completed before any status claim. The claims-requires table (lines 43-50) maps each type of claim to its specific evidence requirement.
2. **Subagent Distrust Directive**: The spec-reviewer prompt template includes "The implementer finished suspiciously quickly" as a framing device that primes the reviewer to be skeptical. This is deliberately adversarial -- it creates a conflict of perspective between the implementer (who claims success) and the reviewer (who assumes failure).
3. **24 Failure Memories**: The verification skill cites concrete past failures as social proof and authority evidence. "Honesty is a core value. If you lie, you'll be replaced" adds a threat mechanism.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs generate confident completion claims without verification. In multi-agent architectures, this compounds: the implementer claims success, the controller trusts the claim and proceeds to the next task, and the unverified work accumulates. The "24 failure memories" document the concrete consequences: undefined functions shipped, missing requirements, broken trust.

### How Common Is This Failure
The framework treats this as a critical and frequent failure. The "24 failure memories" citation and the "I don't believe you" incident suggest this was a persistent, trust-breaking problem. The verification skill's description field is the longest in the framework (75 words), indicating high priority for skill activation.

### Model Specificity
All LLMs generate confident-sounding text regardless of actual verification. Claude models specifically produce agreeable, positive language that can be mistaken for verified claims. In multi-agent architectures, the implementer subagent may be a less capable model (per SDD's model selection guidance), making hallucinated completion more likely.

## Layering

### Layer Depth
Two-layer defense: (1) Self-verification gate prevents the agent from making unverified claims about its own work. (2) Subagent distrust prevents the controller from accepting unverified claims from delegated agents. The spec-reviewer prompt's "finished suspiciously quickly" framing creates an adversarial second opinion that serves as an independent check.

### Related Interceptions
- Verification rationalization table (catches excuses for skipping verification)
- TDD verification checklist (8-item verification specific to TDD compliance)
- SDD two-stage review process (spec compliance then code quality -- two independent reviewers)
- Anti-sycophancy forbidden responses (prevents the reviewer from agreeing with the implementer's claims)

### Guards Pattern
Guards the claim-evidence relationship. Without this interception, the agent's outputs become unreliable -- claims of success are decoupled from actual verification. In multi-agent workflows, this interception guards against cascading hallucination where each agent trusts the previous agent's claims.

### Based On Assumption
LLMs are unreliable narrators of their own work quality. The framework assumes that any completion claim from an LLM (whether the agent itself or a subagent) should be treated as potentially hallucinated until independently verified. This is a strong pessimistic assumption motivated by observed failures.

## Effectiveness

### Evidence of Effectiveness
The "24 failure memories" provide the most concrete evidence in the framework. The claims-requires table (7 rows mapping claims to evidence) provides actionable, specific verification requirements rather than generic "check your work" instructions. The "finished suspiciously quickly" framing in the spec-reviewer prompt is an effective priming mechanism that creates healthy skepticism.

### Potential Weaknesses
1. The verification gate depends on the LLM actually running verification commands and reading their output correctly. The LLM could run the command but misinterpret the output.
2. The subagent distrust is one-directional -- the reviewer distrusts the implementer, but there's no mechanism for distrusting the reviewer.
3. **Notable gap**: There is no explicit anti-hallucination interception for code generation itself -- only for claims about code. The LLM could generate code that references nonexistent APIs, uses wrong function signatures, or imports unavailable modules, and the verification gate only catches this if the test/build commands surface it.
4. No anti-hallucination for information retrieval -- the LLM could cite nonexistent files, wrong line numbers, or fabricated error messages during debugging.

### Comparable Approaches
Multi-agent frameworks like AutoGen include role-based review but rarely include explicit distrust directives ("finished suspiciously quickly"). The claims-requires table mapping specific claim types to specific evidence types is distinctive to superpowers.
