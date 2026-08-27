# Interception: Mechanical (80%) vs Semantic (20%) Conflict Classification

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Confidence-driven conflict resolution by an agent that cannot tell *intent* from *text* — agents either over-escalate (everything looks semantic) or over-auto-resolve (everything looks mechanical), wasting either operator time or risking silent regressions
- **Delivery Mechanism**: explicit five-rule mechanical-resolution catalog + four enumerated escalation cases in `rebase-resolver.md`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/rebase-resolver.md
- **Lines**: 95-152
- **Quote** (Rule 1 example):
> ### Rule 1 — CHANGELOG `Unreleased > Added` overlaps
> Both branches added new bullet entries to the same `## Unreleased > ### Added` (or `### Changed`, `### Fixed`) section. The conflict markers wrap both sets of bullets.
> **Resolution: KEEP BOTH.** Different features = different bullets.

(Rules 1-5: CHANGELOG, test additions, code additions non-overlapping, prettier drift, push policy.)

- **Lines**: 180-242 (Escalation cases 1-4)
- **Quote**:
> ### Escalation 1 — Modify-vs-delete
> ### Escalation 2 — Semantic conflict on overlapping lines
> ### Escalation 3 — Verification failure after resolution
> ### Escalation 4 — Iteration cap exceeded

## The Interception

### Trigger
Rebase conflict surfaces. The agent must classify each conflict as mechanical or semantic.

### Redirect
Provide explicit rules:
- **5 mechanical rules** (CHANGELOG overlaps, test additions to same describe, non-overlapping code additions, prettier drift, push-policy) with specific resolution templates.
- **4 escalation cases** (modify-vs-delete, semantic-conflict overlapping lines, verification-failure post-resolution, iteration-cap-exceeded) with specific abort behaviors.

The split is calibrated 80/20 — the framework expects most rebase conflicts to be mechanical and auto-resolvable.

### Mechanism
Prompt-level structural classification. Each rule names a specific conflict shape and prescribes the resolution. Each escalation names a specific abort condition. The rebase-resolver's tool grant (Read, Edit, Bash, Grep, Glob — NO Write) restricts the resolution surface to existing files.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the classification, the agent either:
- Over-auto-resolves: picks a side on a function-body conflict, ships a silent regression.
- Over-escalates: every conflict, including trivial CHANGELOG bullets, requires operator intervention.

The framework specifically observed both modes pre-rebase-resolver (the orchestrator did 6+ manual rounds across PRs #113-115).

### How Common Is This Failure
Common in autonomous parallel runs where `main` moves frequently. The rebase-resolver was created in response.

### Model Specificity
General LLM tendency. The 80/20 calibration assumes typical OSS repo conflict distribution.

## Layering

### Layer Depth
First-order architectural countermeasure. Layered with:
- The 3-attempt iteration cap (further bounds the auto-resolve loop)
- The single-push-owner policy (no push from rebase-resolver — atomic resign + push at slash command)
- The `outcome: escalated` envelope route (orchestrator handles)

### Related Interceptions
- `ai-sdlc--thought--when-in-doubt-escalate-semantic-conflict` — the prompt-level escalation rule
- `ai-sdlc--behavioral-guardrail--rebase-resolver-three-attempt-cap` — the iteration cap
- `ai-sdlc--priority-override--single-push-owner-policy` — the atomicity constraint

### Guards Pattern
Guards the rebase resolution pattern. Reinforces the autonomous-loop's mechanical-vs-judgment split.

### Based On Assumption
Conflicts are classifiable; the 80% mechanical case is rule-based; the 20% semantic case requires intent. The framework refuses to blur the line.

## Effectiveness

### Evidence of Effectiveness
- Provenance: PRs #113-115 motivated the 5 rules + 4 escalations.
- Each rule has a specific failure case (e.g., Rule 4 prettier drift was PR #115's iteration 4 CI failure).
- Hermetic test at `rebase-resolver.test.mjs`.

### Potential Weaknesses
- Classification is interpretive; an edge case ambiguous in both directions defaults to whichever path the agent picks.
- The 5 rules are repo-specific (CHANGELOG style, prettier, test framework); other projects need different rules.
- "Code additions in non-overlapping line ranges" is the most ambiguous of the 5 — heuristic-based.

### Comparable Approaches
Unique to AI-SDLC. Most frameworks don't have a dedicated rebase resolver; AI-SDLC's distinction is the explicit catalog with provenance.

## Theory Linkage

Supports **error-theory** at the architectural level: conflicts are bounded by classification; escalation is structural rather than judgment-dependent. Supports **economic-theory**: cheap rules for 80% of cases; escalation budget reserved for the 20%.
