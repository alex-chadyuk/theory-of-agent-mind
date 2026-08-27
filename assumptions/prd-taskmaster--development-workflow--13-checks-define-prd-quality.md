# Assumption: 13 Specific Checks Determine PRD Quality with Threshold Grading

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 255-498
- **Quote**:
> # ─── Required Elements (9 checks, 5 points each = 45 points) ─────────
> # Check 1: Executive summary exists and is 50-200 words
> ...
> # Check 13: Out of scope defined
> ...
> if pct >= 91:
>     grade = "EXCELLENT"
> elif pct >= 83:
>     grade = "GOOD"
> elif pct >= 75:
>     grade = "ACCEPTABLE"
> else:
>     grade = "NEEDS_WORK"

### Supporting Evidence
- **File**: prd-taskmaster/reference/validation-checklist.md, Lines 290-308 — full scoring rubric: 60 max points (9×5 + 4×3 + penalties), grade thresholds 91/83/75%.
- **File**: prd-taskmaster/script.py, Lines 274-275 — Check 1 specifies the executive summary must be 20-500 words (a wide band); the validation-checklist.md says "50-200 words" — a documentation-vs-code drift.
- **File**: prd-taskmaster/script.py, Lines 330-336 — Check 5 has a special-case: `passed: stories_ok or not ac_counts` — passes if NO stories are found (accommodates minimal template).
- **File**: prd-taskmaster/script.py, Lines 472-475 — score is reduced by `vague_penalty` (max 5 points); negative-effort scoring.

## The Assumption

PRD-Taskmaster encodes its theory of "what makes a PRD good" as 13 specific deterministic regex/structural checks (9 required @ 5 pts each = 45, 4 taskmaster-specific @ 3 pts each = 12, plus a vague-language penalty up to -5), with grade-band thresholds at 91% / 83% / 75%. The framework asserts that this score, computed from regex matches against markdown sections, is meaningfully predictive of PRD quality and downstream implementation success.

## Why This Is an Assumption

These 13 checks are the framework's authored opinion. Other PRD-evaluation frameworks would emphasize different attributes (stakeholder alignment, problem clarity, market fit, technical-risk identification). PRD-Taskmaster's 13 are heavily tilted toward (a) structural completeness (sections X, Y, Z exist), (b) lexical absence of vague words, (c) Taskmaster-readiness (numbered REQs, dependencies, task-breakdown hints). The specific grade thresholds (91 / 83 / 75) are uncalibrated — there is no derivation showing PRDs at 91% outperform PRDs at 90% in any measurable way.

## Implications

- A PRD that is rich in domain-specific risk analysis but lacks an "Executive Summary" heading scores 5 points lower despite being more useful.
- The validator's regex approach means a PRD that uses non-standard headings (e.g., "Background" instead of "Problem Statement") will fail multiple checks — it rewards conformance to the comprehensive template's heading set.
- The "User Stories" check (#5) deliberately PASSES when no stories are found (`stories_ok or not ac_counts`) — accommodating the minimal template. This is a special-case kludge that hides quality issues for users on the minimal template.
- The vague-word penalty caps at 5 points — a PRD with 50 vague words is penalized identically to one with 5.
- The doc / code drift on the executive-summary word count (validation-checklist.md says 50-200, script.py says 20-500) means the checklist-as-spec and the script-as-implementation can disagree without anyone noticing.
- "NEEDS_WORK" (<75%) triggers "strongly recommend fixing before proceeding" (SKILL.md:164) — soft, not hard. The user can override.

## Dependencies and Conflicts

### Depends On
- Markdown-heading regex matching is a reliable proxy for content presence.
- The 13 selected checks cover the relevant quality dimensions.
- The grade-band thresholds discriminate quality meaningfully.
- "GOOD" PRDs (83-90%) actually produce better outcomes than "ACCEPTABLE" (75-82%).

### Conflicts With
- Semantic / embedding-based quality evaluation.
- Frameworks with stakeholder-driven validation (peer review by humans, not a script).
- Frameworks that distinguish quality by domain (security review for auth features, accessibility review for UI features).

### Related Patterns
- Validation-driven gate as `organizational/review-gate`.
- Hardcoded scoring formula as `economic/effort-allocation` (effort goes into structural checks).

### Related Interceptions
- The 13-check scorer IS the interception against poor specs.
- "NEEDS_WORK strongly recommend fixing" (SKILL.md:164) attention-director.

### Theory Linkage
- **quality-theory** (process-correct): quality is defined by structural conformance, not by stakeholder satisfaction or downstream outcomes.
- **specification-theory** (formal-translation): the spec quality is itself measured formally — recursion of the formal-translation principle.
