# Interception: Scope Discipline — Do Not Flag Unchanged Code

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Out-of-scope reviewer expansion — the reviewer agent, having loaded the PR diff *plus* surrounding context, generalises into "while we're here, this other code looks bad too." Findings on code the PR did not change inflate the verdict, drag the author into argued-about scope creep, and pollute the audit trail with judgments the reviewer wasn't asked to render.
- **Delivery Mechanism**: prompt-text (review-principles.md Principle 7, Scope Discipline)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-principles.md
- **Lines**: 47-52
- **Quote**:
> ## 7. Scope Discipline
>
> Do not flag:
> - Issues deferred to a future phase (check PR description)
> - Test patterns that differ from your expectation but exist (check all test files)
> - Code the current PR did not change

## The Interception

### Trigger
A reviewer thought of the form "this code is bad" applied to code the PR did not modify — typically surfaced when the reviewer:
1. Reads surrounding context to honor Principle 4 (Context Awareness), and
2. Encounters a pattern in that surrounding code that triggers a known-anti-pattern recognition, and
3. Adds the pattern to the verdict because it's "right there in the file."

The trigger phrase is paraphraseable as "while reading the surroundings, I noticed X" — Principle 7 catches the reviewer the moment that thought becomes a finding.

### Redirect
Three explicit suppression rules:
- **Deferred phases** — if the PR description names work as future-phase, do NOT flag it as missing here.
- **Existing test patterns** — a test style that differs from your expectation but ALREADY EXISTS in the test suite is the project convention; do NOT flag it.
- **Unchanged code** — if the line is not in the diff, it is not in scope.

The reviewer must verify, before raising any finding, that the finding's locus is **inside the PR diff**.

### Mechanism
Inline principle in `review-principles.md`. Loaded by every reviewer agent on session-start via the `get_review_policy` MCP tool and referenced from `code-reviewer.md`, `code-reviewer-codex.md`, `test-reviewer.md`, `test-reviewer-codex.md`, `security-reviewer.md`. The principle is **durable** — it replaces a per-pattern allowlist with a general rule that applies even to unseen patterns.

Principle 7 *composes* with Principle 4 (Context Awareness): Principle 4 instructs the reviewer to read surroundings before flagging, and Principle 7 prevents that read from leaking into out-of-scope findings. Without 7, Principle 4 would systematically expand reviewer scope; without 4, the reviewer would flag context-blind anti-patterns. The pair is the framework's deliberate scope-management protocol.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer reads the PR diff, then opens an adjacent file to honor Context Awareness, notices a 2-year-old function that uses an outdated pattern, and flags it. Author either (a) fixes the unrelated code (scope creep, larger diff, higher risk), or (b) argues "out of scope" and the reviewer (a model) may not back down without a deterministic signal. Either path costs cycles. Multiplied across three parallel reviewers, the noise floor rises enough that real findings get drowned.

The principle also addresses two specific subclasses the framework names explicitly:
- **Deferred-phase noise** — large initiatives ship in phases; flagging "phase 2 missing" on phase 1's PR misframes the contract.
- **Test-style imposition** — a reviewer with strong opinions about test structure flagging existing-but-different test patterns as bugs.

### How Common Is This Failure
The framework's promotion of Scope Discipline to Principle 7 of 7 (the *closing* principle, after which findings should be emitted) signals it as the last filter before output — the framework treats scope leak as common enough that a final-pass discipline check is warranted. The companion principle `ai-sdlc--llm-behavior--reviewer-calibration-via-exemplars` (review-exemplars.yaml) reinforces this with labeled examples of in-scope vs out-of-scope findings.

### Model Specificity
LLMs are pattern-matching engines and naturally generalize from "this is the PR diff" to "this is the codebase I'm responsible for." Without explicit scope framing, they treat the entire visible window as fair game for findings. The interception names *the very behavior they will default to* and redirects it.

## Layering

### Layer Depth
First-order thought interception. Pairs with:
- **Principle 4 (Context Awareness)** — Principle 7 is its anti-amplifier; together they form the read-surroundings / flag-only-the-diff protocol.
- **Principle 1 (Evidence-First)** — even when an unchanged-code finding *can* be traced (Principle 1 satisfied), Principle 7 still suppresses it because the locus is out of scope.
- **Principle 6 (Signal Over Noise)** — scope discipline is one source of noise reduction; signal-over-noise is the broader frame.

### Related Interceptions
- `ai-sdlc--thought--evidence-first-no-trace-no-flag` — Principle 1 partner
- `ai-sdlc--thought--context-awareness-before-flag` — Principle 4 pair (this principle's complement)
- `ai-sdlc--thought--theoretically-possible-not-critical` — Principle 5 severity partner
- `ai-sdlc--attention-director--review-policy-trust-boundary-table` — the explicit trusted/untrusted source list referenced by Principle 3

### Guards Pattern
Guards `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` — the reviewer epistemology only works if reviewers stay inside their assigned surface. Also guards `ai-sdlc--organizational--three-parallel-reviewers-with-independence` — three parallel reviewers each generating out-of-scope findings would compound noise; scope discipline keeps the parallel signal clean.

### Based On Assumption
LLM reviewers, given visible window + recognizable anti-pattern, will flag the anti-pattern regardless of whether it's in scope. The fix is to explicitly redirect attention from "what's wrong in this file" to "what's wrong in *this diff*." Codified in the broader assumption `ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history`.

## Effectiveness

### Evidence of Effectiveness
- Promoted to Principle 7 — the *last* principle, applied as a final-pass scope check before findings are emitted.
- Three concrete suppression cases enumerated (deferred phases, existing test patterns, unchanged code), each addressing a recurring failure observed in practice.
- Reinforced by `review-exemplars.yaml` corpus with labeled in-scope vs out-of-scope examples.
- Codified in **all five reviewer agent prompts** (code-reviewer, code-reviewer-codex, test-reviewer, test-reviewer-codex, security-reviewer) via the shared `review-principles.md`.

### Potential Weaknesses
- "Code the current PR did not change" requires the reviewer to know what the diff is — if the diff is presented poorly (e.g., full-file view rather than hunks), the boundary blurs.
- "Issues deferred to a future phase (check PR description)" assumes the PR description names the phasing; PRs with vague descriptions provide no anchor.
- The principle is suppressive, not corrective — a reviewer that *should* have flagged something subtle in-scope but didn't has no remediation here (Principle 1 covers the inverse case).

### Comparable Approaches
OpenSpec's review principles include severity calibration but not an explicit scope-discipline rule. Spec Kit and PRD-Taskmaster have lighter review surfaces that don't generate the multi-reviewer noise this principle prevents. AI-SDLC's distinction is the **explicit enumeration of three scope-leak subclasses** rather than a generic "stay on topic" instruction — naming the failure mode makes it catchable.

## Theory Linkage

Anchors AI-SDLC's **quality-theory** in the outcome-correct direction at the review surface: a finding is high-quality only if it is **in scope**, even if it would be in-scope on a different PR. Also supports **error-theory** (architectural side): scope leak is framed as a structural reviewer-bound problem with a deterministic suppression rule, not a "be careful" instruction.
