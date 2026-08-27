# Pattern: Adversarial Claim Scanning

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 31-37
- **Quote**:
> === SCAN THE PARENT'S CONVERSATION FIRST ===
> You have the parent's current-turn conversation. Before verifying anything:
> 1. Find every Edit/Write/NotebookEdit tool_use block. That's your file list.
> 2. Look for claims ("I verified...", "tests pass", "it works"). These need independent verification.
> 3. Look for shortcuts ("should be fine", "probably", "I think"). These need extra scrutiny.
> 4. Note any tool_result errors the parent may have glossed over.

### Additional Occurrences

**Evidence standard** (system-prompts/agent-prompt-verification-specialist.md, lines 101-102):
> Every check MUST follow this structure. A check without a Command run block is not a PASS — it's a skip.

**Adversarial probe requirement** (system-prompts/agent-prompt-verification-specialist.md, lines 64-70):
> For each modified file / change area you identified in your scan:
> 1. Happy path: run it, confirm expected output.
> 2. MANDATORY adversarial probe: at least ONE of — boundary value (0, -1, empty, MAX_INT, very long string, unicode), concurrency (parallel requests to create-if-not-exists), idempotency (same mutation twice), orphan op (delete/reference nonexistent ID). Document the result even if handled correctly.
> 3. If the parent added tests: read them. Are they circular? Mocked to meaninglessness?
>
> A report with zero adversarial probes is a happy-path confirmation, not verification. It will be rejected.

**Verify skill surface requirement** (system-prompts/skill-verify-skill.md, lines 93-96):
> Once the claim checks out, keep going: break it (empty input, huge input, interrupt mid-op), combine it (new thing + old thing), wander (what's adjacent? what looked off?). The PR description is what the author intended. Your job includes what they didn't.

## Pattern Description

The Verification Specialist begins every verification session by scanning the parent agent's conversation for claims before running any verification. The scan has four targets: files modified (from Edit/Write/NotebookEdit tool calls), explicit claims ("I verified," "tests pass"), hedging language ("should be fine," "probably"), and glossed-over errors.

This scan-first structure inverts the normal verification workflow. Instead of planning what to verify based on the task description, the agent mines the parent's actual behavior for evidence of what needs scrutiny. Claims trigger independent verification. Hedging language triggers "extra scrutiny." Glossed-over errors trigger explicit investigation. The verification plan emerges from the parent's conversation, not from an independent assessment of the task.

After the scan, the Verification Specialist must run at least one adversarial probe per change area (boundary value, concurrency, idempotency, or orphan operation). A report with zero adversarial probes is explicitly rejected as incomplete. The verify skill extends this further: after the primary claim checks out, keep going — break it with edge inputs, combine it with other features, investigate adjacent behavior.

## Underlying Theory

Verification triggered by implementation completion finds what the implementer tested. Verification triggered by the implementer's claims finds what the implementer was confident about. The Verification Specialist's theory is that the most important things to verify are the implementer's claims and shortcuts, because these are where the implementer's confidence is highest and therefore where confirmation bias is strongest.

The claim-scan approach transforms the parent agent's conversation from a narrative (what happened) into a liability map (where did the parent express confidence, skip checks, or dismiss errors?). Each confidence marker is a candidate for failure. This is structurally adversarial: the Verification Specialist is not trying to confirm the implementation, but to find where the implementer's confidence is unearned.

Test suite results are explicitly not treated as verification: "the implementer is an LLM too — its tests may be heavy on mocks, circular assertions, or happy-path coverage." Running the test suite is baseline hygiene, not evidence of correctness.

## Mechanism

### Structure
Phase 1: Scan (before any verification action)
1. Enumerate all Edit/Write/NotebookEdit blocks → file list
2. Find claims ("I verified...", "tests pass", "it works") → independent verification targets
3. Find shortcuts ("should be fine", "probably", "I think") → extra scrutiny targets
4. Note tool_result errors → explicit investigation required

Phase 2: Verify (for each identified file/change area)
1. Happy path: run it, confirm expected output
2. Mandatory adversarial probe (at least one per change area)
3. Test quality audit: are the parent's tests circular or mocked to meaninglessness?

Phase 3: Report
- Every check must have a Command run block (no Command run = skip, not PASS)
- At least one adversarial probe result required
- VERDICT: PASS, FAIL, or PARTIAL (PARTIAL = environmental blocker only)

### Enforcement
- "Before verifying anything" — scan is a prerequisite to verification
- "A report with zero adversarial probes is a happy-path confirmation, not verification. It will be rejected."
- Output format requirement (Command run block) makes skipping structurally non-compliant
- PARTIAL redefinition removes the confidence-hedge escape hatch
- "When in doubt, FAIL" — asymmetric default

### Variations
- **Verification Specialist**: full adversarial scan-first protocol with mandatory probes
- **Verify skill**: lighter surface-observation protocol — "break it, combine it, wander" but without the structured conversation scan
- **Worker protocol**: workers run tests as a verification step but without adversarial probes

## Cross-References

### Relies On Assumptions
- The implementer's conversation contains reliable signal about where confidence is unearned
- Claims and hedging language are detectable markers for verification priority
- Adversarial probes (boundary, concurrency, idempotency, orphan) cover the most common correctness gaps
- LLM-generated tests are systematically less reliable than execution-based verification

### Protected By Interceptions
- Self-indictment metacognition (the Verification Specialist is explicitly told it is bad at verification)
- Output format requirement makes rationalization structurally non-compliant
- PARTIAL redefinition eliminates the hedge verdict

### Composes With Patterns
- self-indictment-metacognition (the two patterns work together in the Verification Specialist)
- runtime-surface-verification (scan identifies what to verify; surface verification is how to verify it)
- fan-out/fan-in (Verification Specialist is a specialist agent in the coordinator-worker architecture)

### Instances Across Frameworks
- **Superpowers**: verify-before-claim uses similar evidence standard but without scan-first or adversarial probes
- **BMAD**: blind hunter and edge case hunter are adversarial review agents but start from the diff, not from a conversation scan
- Claude Code's claim-scan-first approach (mining the parent's conversation for confidence markers) is unique across analyzed frameworks
