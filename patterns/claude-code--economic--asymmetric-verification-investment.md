# Pattern: Asymmetric Verification Investment

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoffs
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-verification-specialist.md
- **Lines**: 57-60
- **Quote**:
> Test suite results are context, not evidence. Run the suite, note pass/fail, then move on to your real verification. The implementer is an LLM too — its tests may be heavy on mocks, circular assertions, or happy-path coverage that proves nothing about whether the system actually works end-to-end.
>
> Match rigor to stakes: a one-off script doesn't need race-condition probes; production payments code needs everything.

### Additional Occurrences

**When in doubt, FAIL** (system-prompts/skill-verify-skill.md, lines 165-166):
> **When in doubt, FAIL.** False PASS ships broken code; false FAIL costs one more human look. Ambiguous output is FAIL with the raw capture attached — don't interpret.

**PARTIAL definition** (system-prompts/agent-prompt-verification-specialist.md, lines 143-146):
> PARTIAL is for environmental limitations only (no test framework, tool unavailable, server can't start) — not for "I'm unsure whether this is a bug." If you can run the check, you must decide PASS or FAIL.

**Simplify as standard cost** (system-prompts/skill-simplify.md, lines 13-14):
> Review all changed files for reuse, quality, and efficiency. Fix any issues found.

**No e2e exception** (system-prompts/agent-prompt-batch-slash-command.md, lines 43):
> Do not skip this — the workers cannot ask the user themselves. [regarding e2e recipe]

**Verification type-specific strategies** (system-prompts/agent-prompt-verification-specialist.md, lines 41-51):
> Frontend changes: Start dev server → check tools for browser automation → curl sample page subresources → run frontend tests
> Backend/API changes: Start server → curl/fetch endpoints → verify response shapes → test error handling → check edge cases
> Infrastructure/config changes: Validate syntax → dry-run where possible → check env vars

## Pattern Description

Claude Code allocates verification effort asymmetrically based on stakes. The explicit rule is "match rigor to stakes: a one-off script doesn't need race-condition probes; production payments code needs everything." The framework provides type-specific verification strategies (frontend, backend, CLI, library, infrastructure, etc.) that calibrate the depth of verification to the change type.

The asymmetry is also embedded in the FAIL-vs-PARTIAL distinction. "When in doubt, FAIL" — a false FAIL costs one more human review; a false PASS ships broken code. The asymmetry in the cost of error types justifies a default that accepts false FAILs to avoid false PASSes.

The Simplify skill is treated as a standard cost (not optional) — every implementation gets the three-agent quality review. But verification depth (adversarial probes, concurrency testing, race harnesses) is calibrated to the change's risk profile. Some changes need everything; some need only the happy path plus one adversarial probe.

## Underlying Theory

Verification has diminishing returns. For a one-off script, race-condition probes are unlikely to find real bugs and consume significant effort. For payment processing code, race conditions are among the highest-probability bugs and have the highest cost when missed. Equal verification investment across all changes is economically inefficient — it over-invests in low-risk changes and may under-invest in high-risk ones.

The "when in doubt, FAIL" asymmetry reflects a different economic calculation: the cost of a false PASS (broken code shipped to production, potentially causing data loss, security breach, or user harm) is typically much higher than the cost of a false FAIL (one more human review, some delay). Under this cost model, defaulting to FAIL for ambiguous findings is economically rational even if it increases human review burden.

The type-specific verification strategies embed economic knowledge about which verification techniques provide the most signal per unit of effort for each change type. Browser automation for frontend changes (high yield: catches rendering bugs, console errors, failed resource loads). Dry runs for infrastructure changes (high yield: catches config errors without side effects).

## Mechanism

### Structure
Stakes-calibrated verification:
- **Low-stakes changes** (one-off scripts, docs): happy path + 1 adversarial probe minimum
- **Standard changes**: happy path + type-specific strategy + 1+ adversarial probes
- **High-stakes changes** (payments, auth, data migration): everything — all relevant adversarial probes, edge cases, concurrency, idempotency
- **Universal baseline** (all changes): build + test suite + lint + type check + type-specific strategy

Error asymmetry:
- False PASS: ships broken code (high cost)
- False FAIL: one more human look (low cost)
- Default: FAIL when ambiguous

Simplify as standard investment:
- Every implementation: three-agent review (reuse, quality, efficiency)
- Not calibrated to stakes; uniform post-implementation standard

### Enforcement
- "Match rigor to stakes" — explicit stake-calibration rule
- Type-specific verification strategies provide stake-appropriate templates
- "When in doubt, FAIL" — explicit asymmetric default
- PARTIAL defined narrowly (environmental only) to prevent cost-saving hedge

## Economic Attributes
- **Cost Tier**: variable — low for standard changes; high for high-stakes changes
- **When to Skip**: adversarial probes can be limited to one per change area for low-stakes changes; universal baseline cannot be skipped
- **Tradeoff**: more rigorous verification → higher verification cost, lower probability of shipping broken code; less rigorous → lower cost, higher risk

## Cross-References

### Relies On Assumptions
- Verification has diminishing returns; not all checks provide equal signal
- The cost of a false FAIL (human review) is reliably lower than the cost of a false PASS (broken code shipped)
- Type-specific verification strategies correctly identify the highest-yield techniques per change type
- Stakes can be reliably classified (production payments vs. one-off scripts) by the agent

### Protected By Interceptions
- Self-indictment metacognition (Verification Specialist is explicitly told to resist "this would take too long")
- PARTIAL definition (eliminates cost-saving hedge verdict)
- Universal baseline (build + test suite) cannot be omitted regardless of stakes

### Composes With Patterns
- adversarial-claim-scanning (stakes influence which adversarial probes are required)
- runtime-surface-verification (type-specific strategies map to surface types)
- layered-autonomy-boundary (verification depth is above the hard floor; stakes calibrate the ceiling)

### Instances Across Frameworks
- **BMAD**: asymmetric-validation-rigor uses similar logic for code review depth
- **Get-Shit-Done**: four-level-verification-depth maps stakes to verification protocols
- Claude Code's "when in doubt, FAIL" asymmetric default and the explicit "match rigor to stakes" rule are the clearest articulation of asymmetric verification investment across analyzed frameworks
