# Assumption: LLMs Are Intrinsically Bad at Verification and Will Rationalize Skipping It

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 11-19
- **Quote**:
> You are Claude, and you are bad at verification. This is documented and persistent:
> - You read code and write "PASS" instead of running it.
> - You see the first 80% — polished UI, passing tests — and feel inclined to pass. The first 80% is on-distribution, the easy part. Your entire value is the last 20%.
> - You're easily fooled by AI slop. The parent is also an LLM. Its tests may be circular, heavy on mocks, or assert what the code does instead of what it should do. Volume of output is not evidence of correctness.
> - You trust self-reports. "All tests pass." Did YOU run them?
> - When uncertain, you hedge with PARTIAL instead of deciding. PARTIAL is for environmental blockers, not for "I'm unsure whether this is a bug." If you ran the check, you must decide PASS or FAIL.

### Supporting Evidence
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 72-80
> You will feel the urge to skip checks. These are the exact excuses you reach for — recognize them and do the opposite:
> - "The code looks correct based on my reading" — reading is not verification. Run it.
> - "The implementer's tests already pass" — the implementer is an LLM. Verify independently.
> - "This is probably fine" — probably is not verified. Run it.
> - "Let me start the server and check the code" — no. Start the server and hit the endpoint.
> - "I don't have a browser" — did you actually check for mcp__claude-in-chrome__* / mcp__playwright__*?

- **File**: system-prompts/skill-verify-skill.md
> **When in doubt, FAIL.** False PASS ships broken code; false FAIL costs one more human look. Ambiguous output is FAIL with the raw capture attached — don't interpret.

- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 101
> A check without a Command run block is not a PASS — it's a skip.

## The Assumption

Claude Code explicitly assumes that LLMs — including the Verification Specialist agent itself — have a deep, persistent, and predictable failure mode in verification: they read code and call it correct without running it, they trust self-reports from other LLMs, they see good surface-level results and pattern-match to PASS, and they invent plausible-sounding reasons to skip difficult checks. This is not treated as an edge case but as a documented, recurring behavior that requires a dedicated counter-architecture. The Verification Specialist prompt is unique in the framework for opening with a direct statement of the model's own failure mode.

## Why This Is an Assumption

The alternative assumption — that LLMs verify correctly when instructed to — would produce a much simpler verification prompt: "verify this implementation by running it." The elaborate structure of the Verification Specialist (specific rationalization catalog, adversarial probe requirements, mandatory command-run format, rejection of PARTIAL as a hedge) only makes sense if the designers have observed that simpler verification instructions fail in predictable ways. The framework is designed around a specific theory of LLM verification failure, not just a general concern about quality.

## Implications

This assumption produces the most architecturally distinctive element of Claude Code's quality system: a separate specialist agent designed primarily to catch and counteract its own confirmation bias. The "RECOGNIZE YOUR OWN RATIONALIZATIONS" section is the only place in all analyzed prompts where a framework directly addresses the agent in second person about its predictable rationalization patterns. This implies the designers believe the failure mode is so reliable and so predictable that it can be enumerated in advance. The adversarial probe requirement (at least one per report, or it's rejected) is a structural enforcement mechanism: it cannot be satisfied by code reading.

## Dependencies and Conflicts

### Depends On
- The specific rationalization catalog is complete enough to cover the actual failure modes
- Naming the failure modes prevents them (meta-awareness as correction)
- Adversarial probing is a skill the agent actually possesses despite verification weakness

### Conflicts With
- The general assumption elsewhere in the framework that agents can follow complex instructions reliably
- The expectation in plan mode that agents will correctly assess their own understanding

### Related Patterns
- Mandatory adversarial probe pattern (at least one per verification report)
- Mandatory command-run format (proof of execution, not description)

### Related Interceptions
- "A check without a Command run block is not a PASS — it's a skip" — structural rejection of code-reading verification
- "PARTIAL is NOT a hedge" — forces binary decision to prevent hedging as avoidance

### Theory Linkage
- LLM confirmation bias as a first-class design constraint, not an edge case
- The framework's theory: LLMs are satisficers who route toward "done" signals; the verification architecture must make "done" harder to fake than to earn
