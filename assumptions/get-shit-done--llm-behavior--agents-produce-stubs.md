# Assumption: Agents Default to Producing Stubs and Placeholders

## Metadata
- **Framework**: get-shit-done
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/verification-patterns.md
- **Lines**: 1-5
- **Quote**:
> Existence ≠ Implementation. A file existing does not mean the feature works. Verification must check: 1. Exists, 2. Substantive, 3. Wired, 4. Functional.

### Supporting Evidence
- **File**: get-shit-done/references/verification-patterns.md, lines 20-54 — Extensive stub detection patterns (TODO, FIXME, placeholder, "return null", "return {}", empty handlers, hardcoded values) occupying 35+ lines of grep patterns.
- **File**: agents/gsd-executor.md, lines 391-396 — Pre-summary stub scanning: "scan all files created/modified in this plan for stub patterns: Hardcoded empty values, Placeholder text, Components with no data source wired."
- **File**: agents/gsd-verifier.md — Goal-backward verification specifically designed to catch "task completed but goal not achieved" scenarios.

## The Assumption

GSD assumes that LLMs, when executing coding tasks, frequently produce superficial implementations — files that exist and may compile but contain placeholder content, empty handlers, hardcoded values, and missing wiring. The framework devotes extensive infrastructure to detecting this failure mode: 35+ grep patterns for stub detection, 4-level verification depth, pre-summary stub scanning, and a dedicated verifier agent that distrusts executor claims. This implies the framework's authors have repeatedly observed agents claiming completion while delivering skeleton code.

## Why This Is an Assumption

The intensity of stub detection suggests this is a frequently observed failure mode, not a theoretical concern. However, newer models may produce stubs less frequently. A framework targeting a more capable model might reduce verification overhead. The assumption also implies that agents are better at creating files than at wiring them together — they can scaffold but struggle with integration.

## Implications

Drives the 4-level verification depth (Existence → Substantive → Wired → Data Flowing), the pre-summary stub scan in the executor, and the verifier agent's "Do NOT trust SUMMARY.md claims" distrust directive. Every verification path includes grep-based checks for placeholder patterns. The framework treats "the file exists" as near-worthless evidence compared to "the code actually works."

## Dependencies and Conflicts

### Depends On
- LLMs actually produce stubs frequently enough to justify the detection overhead
- Grep-based detection reliably catches real stubs without false positives
- The 4-level verification depth is practical for automated checking

### Conflicts With
- Assumptions about high model capability that would make stub detection unnecessary
- The agent's own confidence signals (the framework explicitly distrusts these)

### Related Patterns
- Goal-backward verification (catches stubs via outcome-based checking)
- 4-level verification depth (systematic stub detection methodology)

### Related Interceptions
- Stub detection patterns (the grep patterns themselves)
- Verifier distrust directive ("Do NOT trust SUMMARY.md claims")
