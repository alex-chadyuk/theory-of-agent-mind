# Assumption: Operator Overrides Are Signals to Learn From, Not Obstacles to Discourage

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/VISION.md`
- **Lines**: 85-89
- **Quote**:
> ## 6. The framework's adopter promise
>
> Adopters of ai-sdlc are buying into the Decision Engine. The framework's contract with them:
>
> - **You frontload thinking. We execute deterministically.**
> - **You set policy. We enforce it consistently.**
> - **You decide. We don't override.** (Operator overrides are first-class signals; the framework learns from them, doesn't fight them.)
> - **You see everything.** (Pipeline observability is non-negotiable — black-box execution destroys the trust the Decision Engine requires.)
> - **You can leave anytime.** (Adapter framework per [RFC-0010 §13](spec/rfcs/RFC-0010-parallel-execution-worktree-pooling.md) and [RFC-0019](spec/rfcs/RFC-0019-embedding-provider-adapter.md): the framework is replaceable at every boundary it owns.)

### Supporting Evidence
- **File**: framework report — quality gates declare `enforcement: hard-mandatory | soft-mandatory | advisory`; soft-mandatory gates carry an `override: { requiredRole: maintainer }` clause.
- `pipeline-cli/src/deps/override-log.ts` (named in directory layout) is a deliberate log of operator overrides.

## The Assumption

The framework explicitly assumes that an operator override is a **signal to learn from**, not an obstacle to fight. When the operator vetoes a DoR verdict, demands a dispatch despite a gate failure, dismisses a reviewer finding as a false positive, or short-circuits a check, the framework logs the override and uses it as calibration input — it does not treat the override as adversarial.

## Why This Is an Assumption

The alternative is the more common pattern in compliance-heavy frameworks: every override is friction, every soft-mandatory gate is a stepping stone to hard-mandatory, the framework's job is to push back. AI-SDLC explicitly inverts this — the framework adapts to operator behaviour. The `override-log.ts` file (in `pipeline-cli/src/deps/`) is the framework's commitment to *track* overrides as data, not to suppress them. This is `strong-default` because the framework still preserves hard-mandatory gates the operator can't override (DSSE attestation, `verify-attestation.yml`'s required check) — but anywhere it can, it lets the operator override and logs it.

## Implications

- Quality gates have three enforcement levels (`advisory | soft-mandatory | hard-mandatory`) with `override: { requiredRole: maintainer }` on soft-mandatory.
- `cli-deps log-override` exists to capture operator-override events programmatically.
- Calibration corpus (`cli-sa-feedback`) treats operator dismissals as labelled training data for future reviewer behaviour.
- The framework's autonomy ledger demotes agents that produced overridden outputs (`autonomy-policy.yaml` demotion triggers on security-finding for 30d, failed-test for 7d) — overrides become inputs to autonomy decisions.
- Vision's adopter promise "You decide. We don't override." is a contract not just about merge actions but about every override the operator might make.

## Dependencies and Conflicts

### Depends On
- Operators using overrides in good faith (not gaming the framework by always overriding).
- The framework actually closing the calibration loop (overrides → corpus → improved behaviour).

### Conflicts With
- Compliance-first frameworks where overrides require justification, audit, and incident review.
- Adversarial-operator models where the framework treats human input as suspect.

### Related Patterns
- Override-as-signal pattern.
- Three-tier enforcement (advisory / soft / hard) with override-by-role.
- Audit-trail-as-learning-substrate pattern (the override log feeds calibration).

### Related Interceptions
- `override-log.ts` is itself an attention-director: it makes overrides observable to the operator AND to the framework's calibration loop.

### Theory Linkage
Linked to the **autonomy theory**: AI-SDLC's autonomy gradient is operator-tunable — operators can override soft-mandatory gates, and the framework learns from those overrides rather than fighting them. Linked to the **compliance theory**: this is a positive compliance posture — compliance via consent and calibration, not via friction.
