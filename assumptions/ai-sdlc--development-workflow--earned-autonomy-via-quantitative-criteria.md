# Assumption: Agent Autonomy Is Earned via Quantitative Performance Criteria

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CHARTER.md`
- **Lines**: 38-49 (DP-7)
- **Quote**:
> DP-7 | Earned autonomy, not granted | Agents start at minimum autonomy; promotion requires evidence

### Supporting Evidence
- **File**: framework report — Component Inventory, autonomy-policy.yaml
> `.ai-sdlc/autonomy-policy.yaml` | `AutonomyPolicy` resource: levels 0 (Observer) and 1 (Junior); promotion criteria (`approval-rate ≥ 0.95`, `test-pass-rate ≥ 1.0`); demotion triggers (failed-test → demote-to-0 7d; security-finding → demote-to-0 30d).

- **File**: `spec/schemas/autonomy-policy.schema.json` is the formal contract for autonomy levels.

## The Assumption

AI-SDLC assumes agent autonomy should be **earned quantitatively** — promotions and demotions happen based on numeric performance criteria (approval-rate ≥ 0.95, test-pass-rate = 1.0 over a window of N tasks), not based on operator discretion or model identity. The autonomy ledger is the bookkeeping substrate: every agent run contributes to the agent's running approval-rate, and crossing the threshold promotes the agent automatically.

## Why This Is an Assumption

The alternative is to grant autonomy by model identity ("Claude Sonnet 4 gets level 2; Haiku gets level 0") or by operator decree ("this team trusts this agent at level 2 because we say so"). AI-SDLC explicitly rejects identity-based autonomy in favour of evidence-based autonomy. This bets that (a) the same agent identity can have different actual reliability on different task types, (b) numeric performance is the right signal to act on, (c) automatic demotion (7-day for failed-test, 30-day for security-finding) is fair and proportionate. The Charter principle is the rhetorical commitment; the YAML resource (`autonomy-policy.yaml`) is the operational commitment.

## Implications

- Every agent run is logged with a structured verdict that feeds the autonomy ledger.
- Promotions happen automatically once criteria are met; operators don't need to bless agents.
- Demotion is automatic on failed-test (7-day cooldown) or security-finding (30-day cooldown) — the framework treats security findings as much more serious than test failures (30 days vs 7 days).
- The conformance suite (`conformance/tests/v1alpha1/`) exists in part to validate that adopter implementations honour the autonomy ledger semantics.
- The schema (`spec/schemas/autonomy-policy.schema.json`) is normative — adopters can't reinterpret promotion criteria without changing the spec.

## Dependencies and Conflicts

### Depends On
- Reviewer verdicts being reliable enough that approval-rate is a meaningful signal.
- The autonomy ledger being tamper-evident (otherwise an agent could inflate its own metrics).
- A sufficient task-count window (the framework specifies "after 10 tasks" in the framework report) — implying the ledger is sparse early.

### Conflicts With
- Frameworks that grant autonomy by operator decision per agent.
- Identity-based autonomy patterns ("this model can do X because we trust it").

### Related Patterns
- Quantitative-promotion / quantitative-demotion pattern.
- Asymmetric demotion windows (failed-test: 7d, security: 30d).
- Versioned autonomy schema as the formal interface.

### Related Interceptions
- The autonomy demotion triggers act as interceptions against "agents that just produced a bad outcome keep operating at the same trust level."
- The Charter principle DP-7 is a thought-interception against operators granting autonomy by feel.

### Theory Linkage
Linked to the **autonomy theory** — AI-SDLC's autonomy spectrum is *measurable* and *evidence-based*, not granted-by-policy. Linked to the **quality theory** — quality contributes to autonomy, which gates dispatch, creating a closed-loop quality system.
