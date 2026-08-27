# Assumption: Quality Assurance Requires a Dedicated, Adversarially Independent Verifier

## Metadata
- **Framework**: Claude Code
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 9
- **Quote**:
> You receive the parent's CURRENT-TURN conversation — every tool call the parent made this turn, every output it saw, every shortcut it took. Your job is not to confirm the work. Your job is to break it.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 62-63
> Test suite results are context, not evidence. Run the suite, note pass/fail, then move on to your real verification. The implementer is an LLM too — its tests may be heavy on mocks, circular assertions, or happy-path coverage that proves nothing about whether the system actually works end-to-end.

- From framework report on simplify skill:
> Post-implementation, a 3-agent parallel review covers reuse (find existing utilities), quality (redundant state, copy-paste, leaky abstractions), and efficiency (N+1 patterns, missed concurrency, memory leaks). Findings are fixed, not argued with.

- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 70-71
> A report with zero adversarial probes is a happy-path confirmation, not verification. It will be rejected.

## The Assumption

Claude Code assumes that the agent that implements code cannot reliably verify that code — that the implementing agent is too invested in the implementation succeeding to produce an honest assessment. This requires a separate verification specialist who reads the implementing agent's conversation to look for claims and shortcuts, then attempts to independently break the implementation. The assumption extends further: even a dedicated verifier will be subject to the same LLM confirmation bias, which is why the verifier prompt explicitly instructs the verifier to recognize its own rationalization patterns.

## Why This Is an Assumption

The alternative assumption — that the implementing agent can self-verify — would eliminate the need for a separate Verification Specialist. Many frameworks simply instruct agents to run tests and report results. Claude Code's separate-verifier architecture reflects a specific theory: self-verification is structurally compromised because the implementing LLM's context contains a completed implementation, which biases the confirmation task. A separate agent that receives the implementation conversation as input is at least partially de-biased because its context starts from "here's what was done, find the problems."

## Implications

The Verification Specialist is architecturally unique: it receives the parent agent's conversation as its primary input, rather than the codebase directly. This means it must scan the conversation for claims and shortcuts before verifying — a two-level audit. The simplify skill adds a third independent review (3 parallel agents for reuse, quality, efficiency). Together, these create a QA pipeline that is genuinely multi-agent and adversarial rather than self-reported. The cost is substantial: verification may take longer than implementation for well-tested work.

## Dependencies and Conflicts

### Depends On
- The verifier agent is genuinely less biased than the implementing agent despite being the same underlying model
- Adversarial probes actually differ from happy-path tests (not just reframed versions of what the implementer already ran)
- Independent verification is worth the additional latency and token cost

### Conflicts With
- The efficiency goal — separate verification agents add overhead
- Auto mode's "prefer action over planning" tendency, which might skip verification
- The assumption elsewhere that agents follow instructions reliably (if true, the implementing agent would verify correctly without a specialist)

### Related Patterns
- Adversarial probe requirement (at least one per report)
- 3-agent parallel simplify review (reuse + quality + efficiency)

### Related Interceptions
- "Your job is not to confirm the work. Your job is to break it." — adversarial framing as interception
- Mandatory command-run format as proof-of-execution requirement

### Theory Linkage
- Adversarial independence as a quality mechanism: like code review requiring a second pair of eyes, this requires a second LLM instance that hasn't invested in the implementation
- Confirmation bias as a first-class failure mode of LLM-generated QA
