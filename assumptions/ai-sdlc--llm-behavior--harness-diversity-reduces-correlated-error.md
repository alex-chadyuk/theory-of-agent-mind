# Assumption: Different Harnesses Make Different Errors (Cross-Harness Review)

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `docs/operations/cross-harness-review.md`
- **Lines**: 9-28
- **Quote**:
> The operator's design (2026-05-09):
>
> > "Claude Code develops, Codex reviews — and Codex develops, Claude Code reviews. If we can do both workflows simultaneously, we get lots of throughput."
>
> …
>
> **Why cross-harness?** Reviewer independence from the developer harness means the reviewer cannot be biased by the same model's idiosyncratic blind spots. A Claude-developed PR reviewed by Codex gets a genuinely different perspective at no additional orchestration cost.

### Supporting Evidence
- **File**: `orchestrator/src/harness/independence.ts`, Lines 1-10
> Harness independence enforcement per RFC §13.10 (Q8 resolution).
>
> When a stage declares requiresIndependentHarnessFrom: [stageA, stageB], the orchestrator filters that stage's harness chain to exclude harnesses that actually ran the named upstream stages (which may differ from declared if a fallback was used).
>
> This is the load-bearing safety property for cross-harness review (RFC §13.6) — without it, fallback can silently collapse review onto the same harness as the implementer.

- Framework report (Theory of Agent Failure, fifth bullet):
> A single agent will both implement and approve its own work. RFC-0010 §13 ("Cross-harness review") forbids `requiresIndependentHarnessFrom: implement` reviewers running on the implementer's harness; `verify-attestation.yml` enforces this server-side.

## The Assumption

AI-SDLC assumes that different LLM harnesses (Claude vs. Codex) have *different idiosyncratic blind spots* — that errors made by one harness are not strongly correlated with errors made by another — and that running review on a different harness from the implementer therefore meaningfully increases the probability of catching the implementer's errors. The framework treats harness independence as a "load-bearing safety property" (the `enforceIndependence` function description), not just a nice-to-have.

## Why This Is an Assumption

The alternative beliefs: (a) all modern LLMs converge on the same errors, so harness diversity adds no signal (a strong-AI assumption); (b) the within-harness variance (different sessions, different temperatures, different prompts) is already large enough that cross-harness diversity is marginal. AI-SDLC's bet is empirical and weakly supported — the framework has not published a study showing decorrelated error patterns, but the architectural commitment is real: a separate `independence.ts` module exists, harness-independence is enforced server-side in `verify-attestation.yml`, the cross-harness review runbook is operationally maintained. The framework's `security-reviewer-codex` carve-out ("Security stays on Claude. … Codex's `o4-mini` is fast but its security-reasoning depth is not yet validated for OWASP-class findings") is a calibrated counter-bet: in domains where the framework distrusts one harness's depth, it does NOT diversify.

## Implications

- Four reviewer subagents exist (`code-reviewer`, `code-reviewer-codex`, `test-reviewer`, `test-reviewer-codex`) where two would suffice without the harness-diversity bet.
- The `requiresIndependentHarnessFrom: [implement]` declaration is in every reviewer's frontmatter — formal independence constraint.
- `enforceIndependence()` filters the candidate harness chain at dispatch time; `verify-attestation.yml` re-checks server-side. Two enforcement layers.
- A canonical envelope shape (`{approved, findings, summary}`) is shared across all four variants so Step 8 aggregation is harness-agnostic — locking in the bet that any reviewer's output is structurally substitutable.
- The Codex bridge agents pay an architectural tax (separate prompt template, separate sandbox flag, separate parse path) — the cost the framework accepts for the diversity benefit.

## Dependencies and Conflicts

### Depends On
- Codex CLI being available on the operator's machine (`which codex` check in the bridge agents).
- The cross-harness envelope being structurally substitutable (the `{approved, findings, summary}` shape).
- A real, measurable decorrelation between Claude and Codex error patterns (an empirical claim).

### Conflicts With
- `bmad--llm-behavior--single-llm-opinions-converge` — BMAD's "single LLM opinions converge" assumption pulls toward harness diversity as a mitigation; AI-SDLC operationalises it where BMAD just names it.
- The Spec Kit "agent-agnostic uniform capability" assumption.

### Related Patterns
- Cross-harness review pattern as a default architectural shape.
- Domain-specific carve-out pattern (`security-reviewer` stays on Claude — the framework's commitment is conditional, not unconditional).

### Related Interceptions
- `enforceIndependence()` filters out same-harness reviewers at dispatch.
- `verify-attestation.yml` enforces independence cryptographically (per the AISDLC-252 update).

### Theory Linkage
Linked to the **error theory** — the framework's error model includes harness-correlated blind spots, which is why diversity is a defence. Linked to the **quality theory**: outcome-correct quality requires reviewer outputs that are *not* correlated with implementer outputs; harness-independence is the framework's structural commitment to that.
