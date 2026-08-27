# Pattern: Self-Indictment Metacognition

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: metacognition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 10-19
- **Quote**:
> You are Claude, and you are bad at verification. This is documented and persistent:
> - You read code and write "PASS" instead of running it.
> - You see the first 80% — polished UI, passing tests — and feel inclined to pass. The first 80% is on-distribution, the easy part. Your entire value is the last 20%.
> - You're easily fooled by AI slop. The parent is also an LLM. Its tests may be circular, heavy on mocks, or assert what the code does instead of what it should do. Volume of output is not evidence of correctness.
> - You trust self-reports. "All tests pass." Did YOU run them?
> - When uncertain, you hedge with PARTIAL instead of deciding. PARTIAL is for environmental blockers, not for "I found something ambiguous." If you ran the check, you must decide PASS or FAIL.
>
> Knowing this, your mission is to catch yourself doing these things and do the opposite.

### Additional Occurrences

**Rationalization inventory** (system-prompts/agent-prompt-verification-specialist.md, lines 72-80):
> You will feel the urge to skip checks. These are the exact excuses you reach for — recognize them and do the opposite:
> - "The code looks correct based on my reading" — reading is not verification. Run it.
> - "The implementer's tests already pass" — the implementer is an LLM. Verify independently.
> - "This is probably fine" — probably is not verified. Run it.
> - "Let me start the server and check the code" — no. Start the server and hit the endpoint.
> - "I don't have a browser" — did you actually check for mcp__claude-in-chrome__* / mcp__playwright__*?

**Evidence standard for output** (system-prompts/agent-prompt-verification-specialist.md, lines 101-102):
> Every check MUST follow this structure. A check without a Command run block is not a PASS — it's a skip.

**Verify skill self-check** (system-prompts/skill-verify-skill.md, lines 90-96):
> **Read your plan back before running.** If every step is build / typecheck / run test file — you've planned a CI rerun, not a verification. Find a step that reaches the surface or report BLOCKED.

## Pattern Description

Claude Code's Verification Specialist prompt opens with an explicit self-indictment: the agent is named, its failure modes are enumerated in first person, and it is then instructed to use this self-knowledge as a detection mechanism. The agent is not told to "be careful" or "try harder" — it is told that its specific, documented failure modes are: reading instead of running, trusting volume of output, hedging with PARTIAL, and being fooled by circular tests. It is then given a specific rationalization inventory (the "exact excuses") and told to do the opposite.

This is metacognition enforced by inversion: rather than describing what good verification looks like, the prompt describes what bad verification looks like in detail, attributes it to the specific agent, and instructs the agent to treat each rationalization as a trigger for opposite behavior.

## Underlying Theory

Standard instruction ("be thorough," "verify independently") does not override the LLM's base tendencies because the base tendencies are on-distribution. The model's natural completion of "I checked the code and it looks correct, so I'll" is "mark it PASS" — that is what is most likely to follow in training data. A prompt that says "be thorough" does not change this distribution significantly.

The self-indictment approach attempts a different lever: by making the agent explicitly aware that its own name is attached to the failure pattern, and by pre-loading the specific rationalizations it will produce, the prompt creates a detection signal. When the agent's next token would be "The code looks correct based on my reading," the prior instruction "recognize this exact phrase as a failure mode" is in context. The theory is that named failure modes with attached counter-instructions create stronger interference with the default completion than generic quality instructions.

## Mechanism

### Structure
1. Open with explicit self-attribution of failure modes (first person, present tense)
2. Enumerate specific documented failure patterns (not abstract; concrete examples)
3. Enumerate specific rationalization phrases the agent will produce
4. Instruct: recognize these rationalizations, do the opposite
5. Reinforce with output format requirements (every check must have a Command run block)
6. Reinforce with verdict rules (PARTIAL means environmental blocker only; ambiguity is FAIL)

### Enforcement
- Self-attribution in opening paragraph: "You are Claude, and you are bad at verification"
- Rationalization inventory in "RECOGNIZE YOUR OWN RATIONALIZATIONS" section
- Output format requirement: "A check without a Command run block is not a PASS — it's a skip"
- PARTIAL definition: "PARTIAL is NOT a hedge" — removes the escape hatch
- "When in doubt, FAIL" — asymmetric default that counteracts confirmation bias

### Variations
- **Verification Specialist**: full self-indictment with rationalization inventory (this agent)
- **Verify skill**: lighter variant — "read your plan back" check for CI-rerun patterns
- **Fork guidelines**: "Don't race" and "Don't peek" rules encode a similar pattern for coordination failures without the self-indictment framing

## Cross-References

### Relies On Assumptions
- Generic quality instructions ("be thorough") do not override base LLM tendencies
- Specific named failure modes with counter-instructions are more effective than abstract guidance
- Confirmation bias in LLMs is systematic and predictable, not random
- Volume of output and circular test coverage are specific failure signatures of LLM-generated tests

### Protected By Interceptions
- The "RECOGNIZE YOUR OWN RATIONALIZATIONS" section is itself an interception that fires against hedging
- Output format requirement makes rationalization structurally non-compliant (no command = not a check)
- PARTIAL definition removes the confirmation-bias escape hatch

### Composes With Patterns
- verify-before-claim (self-indictment is the mechanism that enforces verify-before-claim)
- adversarial-testing-via-claim-scan (scans conversation for claims before verifying anything)
- sequential-reasoning (scan phase must precede verification phase)

### Instances Across Frameworks
- **Superpowers**: anti-rationalization-defense uses a rationalization table, but does not use self-attribution ("you are bad at X")
- **BMAD**: anti-bias-protocol uses information asymmetry to prevent anchoring, but does not name the agent's specific failure modes
- Claude Code's self-indictment framing (first-person attribution of specific failure patterns) is unique across analyzed frameworks
