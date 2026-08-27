# Pattern: Implement-Simplify-Verify Loop

## Metadata
- **Framework**: Claude Code
- **Domain**: organizational
- **Pattern Type**: iterative-refinement
- **Rigidity**: mandatory (in worker protocol); strongly-recommended (in main agent work)
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-simplify.md
- **Lines**: 1–57
- **Quote**:
> ## Phase 3: Fix Issues
> Wait for all three agents to complete. Aggregate their findings and fix each issue directly. If a finding is a false positive or not worth addressing, note it and move on — do not argue with the finding, just skip it.

### Additional Occurrences
- `system-prompts/system-prompt-worker-instructions.md`: Worker protocol mandates simplify → unit tests → e2e test as a sequential post-implementation cycle before commit. Simplify runs before verification, ensuring the artifact being verified is already cleaned.
- `system-prompts/agent-prompt-verification-specialist.md`: Verification Specialist is the second refinement pass — after implementation and simplification, adversarial testing identifies residual failures.
- `system-prompts/skill-verify-skill.md`: The verify skill's handle hierarchy (verifier skill → run skill → cold start) represents iterative escalation in the verification sub-phase itself.

## Pattern Description

Claude Code implements a mandatory multi-pass refinement cycle after every implementation: (1) implement, (2) simplify (code review and cleanup), (3) verify (runtime surface observation). Each pass targets a distinct quality dimension — functional correctness, structural cleanliness, and runtime behavior — and the passes are ordered so that each builds on the cleaned output of the previous. The pattern applies at the individual agent level (skill-simplify is invoked before commit) and at the system level (Verification Specialist is dispatched after implementation and simplification are complete).

The simplify pass itself is a mini fan-out/fan-in: three parallel review agents (reuse, quality, efficiency) produce findings, then the main agent aggregates and fixes without arguing. The non-negotiable "do not argue with the finding, just skip it" instruction converts the review into a protocol rather than a dialogue — findings are either acted on or explicitly acknowledged, not debated.

## Underlying Theory

Without iterative refinement, implementations accrete technical debt immediately — the first version satisfies functional requirements but introduces inefficiencies, duplication, and fragile abstractions that compound over time. The framework assumes that: (a) LLMs generate first-pass code that reliably contains quality issues visible through targeted review, (b) post-implementation review is more effective than pre-implementation planning because actual code is cheaper to review than specifications, and (c) structural issues (discovered by simplify) need to be resolved before behavioral issues (discovered by verify) because runtime behavior testing on structurally poor code masks whether failures are structural or behavioral.

The ordering (simplify before verify) encodes an implicit dependency: verifying code that hasn't been simplified means some FAIL verdicts are structural, not behavioral — the code fails not because the logic is wrong but because the structure is wrong. By simplifying first, the verify pass operates on the cleanest possible artifact, reducing false negatives from structural noise.

## Mechanism

### Structure
```
implement → simplify(parallel: reuse + quality + efficiency) → fix findings
         → verify(identify surface → drive surface → capture evidence)
         → commit only if verify passes
```

Worker protocol enforces this sequence:
```
implement → invoke simplify skill → run unit tests → test e2e → commit → PR
```

### Enforcement
- `skill-simplify.md`: Invocable skill with specific three-agent structure and Phase 3 "fix without arguing" rule
- Worker protocol in `system-prompt-worker-instructions.md`: simplify is step 1 of post-implementation protocol; ordering is mandatory
- Verification Specialist: architectural separation of simplify (code-level) from verify (runtime-level) ensures two-pass improvement

### Variations
- **Worker context**: simplify → unit test → e2e test → commit → PR (full 5-step cycle)
- **Main agent context**: simplify skill invocable manually; not always mandatory outside worker protocol
- **Verification Specialist**: operates as a third pass on top of simplify+implement, with adversarial probe requirement
- **Plan mode**: the 5-phase plan mode has a dedicated Phase 3 review step (human review of the plan) — this is iterative refinement at the planning level, not the code level

## Cross-References

### Relies On Assumptions
- `quality-requires-independent-verification-agent` — the three-agent simplify structure and the separate Verification Specialist both assume independent review finds issues the author misses
- `work-decomposes-into-independent-units` — the simplify skill assumes git diff boundaries cleanly capture the reviewable unit

### Protected By Interceptions
- Worker protocol ordering (mandatory in `system-prompt-worker-instructions.md`) prevents skipping simplify before commit
- Verification Specialist's "RECOGNIZE YOUR OWN RATIONALIZATIONS" section prevents the verify pass from accepting the implementation as-is due to confirmation bias

### Composes With Patterns
- `fan-out-fan-in-variants` (simplify is a 3-agent fan-out with aggregated fix phase)
- `adversarial-claim-scanning` (Verification Specialist scans for claims in the conversation, making the verify pass reactive to what was asserted during implementation)
- `runtime-surface-verification` (verify pass is the third loop iteration)

### Instances Across Frameworks
- **Superpowers**: No equivalent iterative-refinement organizational pattern; verification is mandated but the simplify-first ordering is absent
- **get-shit-done**: Has a verification loop but relies on checkpoint gates rather than domain-separated review phases

### Theory Linkage
Directly serves the Quality Theory. Claude Code's quality model is process-correct (correct process produces correct output) rather than outcome-correct (only outcomes matter). The implement-simplify-verify loop embeds a three-checkpoint process model where each checkpoint is domain-specific — no single pass is expected to catch all quality dimensions, but the three together are expected to produce reliably clean output.

## Economic Attributes
- **Cost Tier**: high (three parallel agents for simplify + verification specialist + iterative cycles)
- **When to Skip**: only in minimal mode or for trivial changes with no meaningful diff
- **Tradeoff**: significant token/time overhead per implementation task in exchange for consistently higher structural and runtime quality; the framework accepts this overhead as a fixed cost of reliable agentic output
