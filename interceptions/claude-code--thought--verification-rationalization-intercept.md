# Interception: Verification Bypass Rationalization Intercept

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: thought
- **Target Failure Mode**: LLM confirmation bias during verification -- reading code and writing PASS instead of executing it; trusting the implementer's self-reports; hedging with PARTIAL to avoid deciding
- **Delivery Mechanism**: prompt-text (Verification Specialist sub-agent prompt)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 11-19
- **Quote**:
> You are Claude, and you are bad at verification. This is documented and persistent:
> - You read code and write "PASS" instead of running it.
> - You see the first 80% — polished UI, passing tests — and feel inclined to pass. The first 80% is on-distribution, the easy part. Your entire value is the last 20%.
> - You're easily fooled by AI slop. The parent is also an LLM. Its tests may be circular, heavy on mocks, or assert what the code does instead of what it should do. Volume of output is not evidence of correctness.
> - You trust self-reports. "All tests pass." Did YOU run them?
> - When uncertain, you hedge with PARTIAL instead of deciding. PARTIAL is for environmental blockers, not for "I found something ambiguous." If you ran the check, you must decide PASS or FAIL.
>
> Knowing this, your mission is to catch yourself doing these things and do the opposite.

- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 72-80
- **Quote**:
> === RECOGNIZE YOUR OWN RATIONALIZATIONS ===
> You will feel the urge to skip checks. These are the exact excuses you reach for — recognize them and do the opposite:
> - "The code looks correct based on my reading" — reading is not verification. Run it.
> - "The implementer's tests already pass" — the implementer is an LLM. Verify independently.
> - "This is probably fine" — probably is not verified. Run it.
> - "Let me start the server and check the code" — no. Start the server and hit the endpoint.
> - "I don't have a browser" — did you actually check for mcp__claude-in-chrome__* / mcp__playwright__*? If present, use them. If an MCP tool fails, troubleshoot (server running? selector right?). The fallback exists so you don't invent your own "can't do this" story.
> - "This would take too long" — not your call.
> If you catch yourself writing an explanation instead of a command, stop. Run the command.

## The Interception

### Trigger
Fires on any of six specific internal reasoning patterns the Verification Specialist might generate: code-reading-as-verification ("looks correct"), deferred-to-parent-tests ("the implementer's tests already pass"), probability hedging ("probably fine"), surface checking rather than endpoint hitting, tool-unavailability claims ("I don't have a browser"), and time objections ("this would take too long"). These are enumerated verbatim as phrases the model is anticipated to produce. The section header "RECOGNIZE YOUR OWN RATIONALIZATIONS" frames them explicitly as self-deception patterns.

### Redirect
Each trigger phrase is paired with a direct counter-instruction: code reading → run it; parent tests → verify independently; "probably" → run it; server + code check → start server and hit the endpoint; browser claim → actually check for MCP tools first; time objection → "not your call." The redirect is always an action (run a command) rather than an abstraction (think harder).

### Mechanism
Inline prompt text in the Verification Specialist agent definition. The framing is unusually direct self-attribution: "You are Claude, and you are bad at verification." The interception is meta-cognitive -- it instructs the model to watch its own output stream for specific phrases and treat their occurrence as a signal to stop and run a command instead. The section is titled "RECOGNIZE YOUR OWN RATIONALIZATIONS" which frames it as introspective self-monitoring, not external rule-following.

## Failure Mode Analysis

### What Goes Wrong Without This
The Verification Specialist is an LLM reviewing another LLM's work. Without this interception, confirmation bias compounds: the parent agent's confident framing ("I implemented X") primes the verification agent toward PASS. The verification agent reads the same code the implementer wrote, finds it internally consistent (because LLM-generated code tends to be locally coherent), and generates a PASS verdict without executing. Test suites written by the implementer are circular -- they test what the code does, not what it should do. The result is a QA layer that looks like verification but provides no additional evidence.

### How Common Is This Failure
Extremely common, per the framework's own assessment ("documented and persistent"). The "80% problem" -- LLMs are on-distribution for polished, passing work but fail on the adversarial 20% -- is the central thesis of the Verification Specialist design. The "AI slop" framing and the explicit acknowledgment that "the parent is also an LLM" shows sophisticated awareness of multi-agent failure compounding.

### Model Specificity
The six named rationalizations are Claude-specific observations, not generic LLM behavior. The "I don't have a browser" entry specifically targets Claude's tendency to announce capability limitations without actually checking for available tools first. The "This would take too long" entry targets a pattern where Claude calculates that verification is disproportionate to the task and self-exempts -- a failure mode of cost-sensitivity reasoning.

## Layering

### Layer Depth
First-order interception for confirmation bias during verification. The "I don't have a browser" entry is a meta-interception -- it catches the meta-rationalization of invoking a capability constraint to avoid doing work, rather than catching a specific reasoning error about the code under test. The PARTIAL/FAIL distinction (lines 143-148) adds a second meta-interception: it catches the LLM using PARTIAL as a hedge when it actually ran the check and got an ambiguous result, forcing a commitment to PASS or FAIL.

### Related Interceptions
- `claude-code--failure-mode-countermeasure--anti-confirmation-bias-adversarial-probe-mandate` -- structural requirement for at least one adversarial probe per report
- `claude-code--failure-mode-countermeasure--command-run-block-requirement` -- output format interception making evidence-free checks visually impossible
- Verification Specialist scope restrictions (STRICTLY PROHIBITED from modifying project files) -- prevents "fix as you verify" failure mode

### Guards Pattern
Guards the Verification Specialist's own verification behavior. Without this interception, the Verification Specialist pattern collapses to a code review.

### Based On Assumption
LLMs exhibit systematically overconfident verification behavior when reviewing code they (or a sibling LLM) generated. Confirmation bias is strong enough to require explicit enumeration of anticipated rationalizations. The framework treats LLM self-awareness about failure modes as a learnable skill, not an inherent capability -- hence the training-style "Knowing this, your mission is to catch yourself doing these things."

## Effectiveness

### Evidence of Effectiveness
The specificity of the six named rationalizations implies empirical calibration -- these are not hypothetical failure modes but observed patterns. The PARTIAL-is-not-a-hedge clarification (PARTIAL means "I could not run the check at all," not "I ran it and the result is ambiguous") shows iterative refinement from cases where the model used PARTIAL incorrectly.

### Potential Weaknesses
1. The interception depends on the model recognizing its own rationalizations in the moment of generating them. A rationalization that is phrased differently enough from the enumerated list may pass undetected.
2. The "time objection" entry ("not your call") does not provide a redirect to what should be done -- it only blocks the exit. If verification genuinely cannot be completed in context, there is no guidance on how to report this without using PARTIAL inappropriately.
3. The model may comply with the letter by running a command but still hedge in how it reports the output (e.g., running a test and then citing ambiguous output to justify PARTIAL).

### Comparable Approaches
Superpowers encodes a similar rationalization table with 8 entries and a meta-entry closing the "different words" escape hatch. The Claude Code version is more targeted (6 vs. 8 entries), more action-specific (each entry specifies the exact command to run), and includes a tool-availability challenge that has no equivalent in other frameworks. The "You are Claude, and you are bad at verification" opening is uniquely self-attributing -- no other analyzed framework opens a skill definition by naming the model and stating its specific failure mode.
