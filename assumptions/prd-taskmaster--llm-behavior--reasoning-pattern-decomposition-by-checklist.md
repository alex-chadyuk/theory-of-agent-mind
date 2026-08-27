# Assumption: Decomposition-by-Checklist Is the Correct Reasoning Pattern for PRD Construction and Review

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md
- **Lines**: 11-25
- **Quote**:
> ## Table of Contents
> 1. [Executive Summary](#executive-summary)
> 2. [Problem Statement](#problem-statement)
> 3. [Goals & Success Metrics](#goals--success-metrics)
> 4. [User Stories](#user-stories)
> 5. [Functional Requirements](#functional-requirements)
> 6. [Non-Functional Requirements](#non-functional-requirements)
> 7. [Technical Considerations](#technical-considerations)
> 8. [Implementation Roadmap](#implementation-roadmap)
> 9. [Out of Scope](#out-of-scope)
> 10. [Open Questions & Risks](#open-questions--risks)
> 11. [Validation Checkpoints](#validation-checkpoints)
> 12. [Appendix: Task Breakdown Hints](#appendix-task-breakdown-hints)

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 89-115 — Discovery questions are explicitly bucketed into Essential (5) / Technical (4) / TaskMaster-specific (3) / Open-ended (1).
- **File**: prd-taskmaster/script.py, Lines 255-498 — Validator runs 13 numbered checks across Required Elements (9) / Taskmaster (4) / Penalties.
- **File**: prd-taskmaster/reference/validation-checklist.md, Lines 213-286 — Manual Validation Checklist organized as Content Quality (3 checks) / Technical Accuracy (3 checks) / Completeness (3 checks) / Taskmaster Readiness (3 checks).
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 326-347 — "Quality Checklist: For each task, verify: [9 checkboxes]".

## The Assumption

PRD-Taskmaster's reasoning pattern at every level is decomposition-by-checklist: PRD construction is decomposed into 12 sections; PRD validation is decomposed into 13 numbered checks; manual review is decomposed into 4 categories of 3 checks each; per-task quality is a 9-item checkbox list. The framework assumes the LLM (and the human reviewer) reasons more reliably about a complex artifact when given a complete enumeration than when asked open-endedly.

## Why This Is an Assumption

A framework that did not make this assumption would either (a) ask the agent to do open-ended reasoning ("review this PRD for problems"), or (b) provide a few high-level prompts and trust the agent to expand them. PRD-Taskmaster goes maximally enumerative. This is consistent with the broader framework philosophy — formal-translation, process-correct quality, structure-based compliance — but it is also a specific bet about LLM reasoning: that complete enumeration outperforms open exploration.

## Implications

- The 12-section PRD template is the framework's enumeration of "the dimensions a PRD must cover" — a missing 13th dimension (e.g., "Compliance / Regulatory") goes uncaptured unless the user adds it manually.
- The 13-check validator's exhaustiveness is itself a claim — it's not just "things to check" but "the checks". A PRD that scores 100% can still be bad along an unchecked dimension.
- The discovery questions' 4-bucket structure forces the conversation into the framework's preferred shape; users with concerns outside the buckets must squeeze them into Question 13 ("Anything else?").
- Decomposition-by-checklist is a correct strategy for known-shaped artifacts but a poor strategy for novel artifacts; the framework is calibrated for routine PRDs.
- The pattern is uniform across novelty levels — the same 12-section template applies to a CRUD API and a novel ML pipeline. (See `novelty-theory: uniform-treatment`.)

## Dependencies and Conflicts

### Depends On
- LLMs reason more reliably with complete enumerations than with open-ended prompts.
- The framework's enumerations (12 PRD sections, 13 checks, 4 question buckets) are complete enough.
- Users will accept the enumeration's frame rather than push back.
- Novel artifacts can be approximated within the standard enumeration.

### Conflicts With
- Frameworks that prefer open-ended exploration (superpowers, OpenSpec).
- Frameworks that adapt the checklist to the artifact's novelty (BMAD's persona-specific reviews).
- Domains where the unknown-unknown is more important than the known-known.

### Related Patterns
- 12-section PRD as `organizational/artifact-cascade` anchor.
- Discovery questions as bucketed `cognitive/decomposition`.
- 13-check validator as exhaustive `behavioral/verify-before-claim`.

### Related Interceptions
- The validator IS the operationalized checklist — running it is the interception against incomplete reasoning.

### Theory Linkage
- **specification-theory** (formal-translation): exhaustive enumeration is the formalism's primary tool.
- **quality-theory** (process-correct): quality = "all checklist items addressed", not "right outcome reached".
- **novelty-theory** (uniform-treatment): the same checklist applies regardless of novelty — explicit position against adaptive treatment.
