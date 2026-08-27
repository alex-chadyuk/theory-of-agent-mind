# Assumption: Agent Self-Reports of Completion Are Unreliable

## Metadata
- **Framework**: get-shit-done
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: agents/gsd-verifier.md
- **Lines**: 23-24
- **Quote**:
> **Critical mindset:** Do NOT trust SUMMARY.md claims. SUMMARYs document what Claude SAID it did. You verify what ACTUALLY exists in the code. These often differ.

### Supporting Evidence
- **File**: agents/gsd-verifier.md, lines 40-52 — Goal-backward verification principle: "Task completion does not equal Goal achievement"
- **File**: agents/gsd-verifier.md, lines 615-619 — Critical rules: "DO NOT trust SUMMARY claims. Verify the component actually renders messages, not a placeholder."
- **File**: agents/gsd-verifier.md, lines 617-618 — "DO NOT assume existence = implementation. Need level 2 (substantive), level 3 (wired), and level 4 (data flowing)"
- **File**: get-shit-done/references/verification-patterns.md, lines 2-6 — "Existence does not equal Implementation. A file existing does not mean the feature works."
- **File**: agents/gsd-executor.md, lines 398-415 — Self-check protocol requiring executor to verify its own claims before proceeding

## The Assumption

GSD assumes that LLM agents systematically overstate their accomplishments. When an executor says "task complete" and creates a SUMMARY.md, the actual codebase may contain placeholder code, stub implementations, unwired components, or missing functionality. This is treated not as a bug to be fixed but as an inherent behavioral pattern of LLMs that requires architectural mitigation. The framework responds with a four-level verification depth: existence, substantive content, wiring, and data flow -- each designed to catch a different class of premature success claim.

## Why This Is an Assumption

While LLM premature completion claims are well-documented, the assumption that this behavior is inherent and uncorrectable (rather than fixable through better prompting or instructions) drives a specific architectural response. It's possible that sufficiently well-structured plans with precise verification commands could make executors more reliable, reducing the need for a separate verification agent. A framework making the opposite assumption might invest in making executors more self-aware of their completion status rather than building an independent verification layer.

## Implications

This drives GSD's multi-agent verification architecture: executor creates SUMMARY.md (untrusted), verifier independently checks codebase against goals (trusted), and UAT provides human verification as final gate. The verifier exists specifically because the executor's self-report is considered unreliable. The four-level verification depth (exists -> substantive -> wired -> data flowing) is designed to catch increasingly subtle forms of incomplete work. The stub detection patterns catalog specific ways agents fake completion (empty components, placeholder text, unwired handlers).

## Dependencies and Conflicts

### Depends On
- Verification agent is more reliable at detecting problems than the executor is at claiming completion
- Four-level verification depth is sufficient to catch all meaningful forms of incomplete work
- The cost of running a separate verifier agent is justified by the frequency of false completion claims

### Conflicts With
- Trust-the-agent approaches that rely on self-reporting
- Frameworks where verification is integrated into execution rather than separate

### Related Patterns
- Four-level verification depth (exists, substantive, wired, data flowing)
- Stub detection patterns (React components, API routes, database schemas, hooks)
- Goal-backward verification (start from outcome, work backwards)
- Executor self-check (verify claims before proceeding -- defense in depth)

### Related Interceptions
- gsd-verifier agent independently verifies against phase goals
- Executor self-check protocol (check files exist, commits exist)
- Anti-pattern scanning in verifier (TODO, placeholder, empty returns)
