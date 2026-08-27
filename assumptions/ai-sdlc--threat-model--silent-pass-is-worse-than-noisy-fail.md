# Assumption: Silent Pass Is Worse Than Noisy Fail

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source

- **File**: `VISION.md`
- **Lines**: 53-62 (§4 "The framework's quality contract")
- **Quote**:
> For the Decision Engine to work, the framework must hold up its end of the contract:
>
> - **Deterministic execution** — given the same well-framed contract, the framework produces the same quality of output. No "AI mood" variability.
> - **Faithful gating** — if the framework's gates pass, the operator can trust the work. If they don't pass, the framework explains why in actionable terms.
> - **Honest failure modes** — when the framework cannot complete a contract, it surfaces that clearly with quarantined work preserved (no silent abandonment).
> - **Self-improvement loop** — every framework failure mode that costs operator time should produce a framework bug task that closes that loop.

And from the §7 anti-patterns table (`VISION.md` line 101):
> | "Silent fallback when the gate fails" | Faithful gating is non-negotiable; if a gate fails, the framework MUST surface it |

### Supporting Evidence

**`set -euo pipefail` everywhere as the default shell discipline** — `.husky/pre-push` line 28 (`set -euo pipefail` on the canonical pre-push gate), enforced by individual gate scripts (`check-coverage.sh`, `check-task-moved.sh`, `check-attestation-sign.sh`, `check-skip-ci-marker.sh`). Every gate script is engineered to abort loudly on the first sub-command failure rather than continue and silently report success.

**`check-skip-ci-marker.sh` substring scan** — the gate refuses commit messages containing any of the five GitHub Actions skip substrings (`[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]`). The framework explicitly names the failure mode this prevents in `developer.md` line 135:
> GitHub Actions parses five literal substrings … case-insensitively, and SUPPRESSES every workflow on commits that carry any of them. That silently disables AI-SDLC's verify-attestation and ai-sdlc-review in one stroke.

**Retirement of `*-docs-only.yml` fallback workflows** — CLAUDE.md "Review attestations" section:
> The former fallback workflows (`ai-sdlc-review-docs-only.yml`, `verify-attestation-docs-only.yml`) have been retired — they caused CANCELLED races on the merge queue.

The retirement is explicit: the prior design tried to *silently fall through* to a lighter workflow on docs-only PRs, and that produced CANCELLED races that *looked like success*. The fallbacks were removed and replaced with inline detection that returns `success` statuses directly (AISDLC-214), preferring explicit-success-or-explicit-fail over silent-cancel.

**Classifier fail-open semantics** — `cli-classify-pr` is engineered to return `ALL_REVIEWERS` on any error (missing binary, unreadable input, low confidence). The fallback is the *loud* path (spawn all reviewers) rather than the *silent* path (skip review). Codified in `ai-sdlc--cognitive--two-stage-deterministic-then-semantic`: "Classifier fall-open is fail-safe: missing binary, unreadable input, or confidence < 0.7 returns ALL_REVIEWERS (no silently-skipped reviews)."

**Honest failure modes as part of the adopter contract** — `VISION.md` §6 "The framework's adopter promise" lists:
> **You see everything.** (Pipeline observability is non-negotiable — black-box execution destroys the trust the Decision Engine requires.)

## The Assumption

AI-SDLC operates on a deep, framework-wide assumption: **detected loud failures cost less than undetected silent passes that propagate.** A gate that fails loudly costs the operator one intervention and is auditable; a gate that silently passes when it shouldn't lets a defect through the pipeline and into a state where its origin is much harder to trace. Therefore: **every gate must speak, every fallback must be explicit, every silent shortcut is an architectural defect.**

The companion entry `ai-sdlc--threat-model--silent-ci-suppression-is-the-worst-failure` is one *instance* of this general posture, specialized to the `[skip ci]` CI-suppression case. This entry captures the **underlying general assumption** that motivates a wide range of design decisions across the framework — including instances that have nothing to do with CI skip tokens (the `set -euo pipefail` discipline, the fail-open classifier, the docs-only workflow retirement, the "honest failure modes" Vision §4 contract, the quarantined-work-preserved language).

## Why This Is an Assumption

The alternative is to **optimize for availability over audit-correctness**: silently fall back when a gate fails so the pipeline keeps moving, accept the audit gap, recover-as-you-can.

That alternative has real merit in some contexts:
- A production CI that runs hundreds of times a day might prefer availability — operators do not want to wake up to "the gate flaked, please intervene."
- A research pipeline might prefer silent fallback so exploration can continue while the substrate is stabilized.
- A user-facing service might prefer silent retries to avoid surfacing internal errors to end-users.

AI-SDLC explicitly **rejects** that trade-off. The framework would rather a gate fail loudly and require operator intervention than silently pass and leave doubt. This is a *position*, not a fact — it reflects the framework's belief that:

1. **Defects compound.** A defect that slips a gate today produces a downstream defect tomorrow whose origin is multiple commits removed. Loud failures interrupt; silent failures cascade.
2. **The Decision Engine requires trustworthy gates.** `VISION.md` §3-4: operators are decision-stewards who delegate execution; if the framework's gates can silently pass, the operator's decisions are no longer reliable.
3. **Operator attention is the scarce resource, not gate-pass count.** The framework would rather burn an operator intervention on a real signal than save the intervention by hiding a problem.

A framework making the opposite assumption would have: pipeline retries with implicit fallback, gate-skip on flakiness, dual workflows where one silently substitutes for the other, no `set -euo pipefail` discipline.

## Implications

The assumption produces a coherent design posture across the framework:

- **`set -euo pipefail` everywhere** — every shell script aborts on the first failure rather than silently continuing past errors.
- **No fallback workflows.** The `ai-sdlc-review-docs-only.yml` / `verify-attestation-docs-only.yml` workflows were retired (CLAUDE.md "Review attestations") precisely because they introduced a silent-substitution path. Replaced with inline detection that returns explicit-success.
- **No `[skip ci]` tolerance.** `check-skip-ci-marker.sh` deterministically blocks pushes containing any of the five skip substrings, preventing the silent-workflow-suppression vector.
- **Classifier fails open (loud), not closed (silent).** `cli-classify-pr` returns ALL_REVIEWERS on error rather than skipping review.
- **Quarantine over silent-abandon.** Vision §4 explicitly names "quarantined work preserved (no silent abandonment)" as a framework contract.
- **Audit events for every bypass.** When a bypass IS warranted (e.g., `EnvHookFailure` data-only retry), it emits `EnvHookSkipped` — the bypass is logged, not silent.
- **Pipeline observability is non-negotiable** (Vision §6) — "You see everything" is the adopter promise.
- **The `[skip ci]` magic-substring rule is enforced at six redundant surfaces** (developer.md, agent-role.yaml, session-start, subagent-start, PreToolUse hook, PermissionRequest hook) — the framework's response to a *single* silent-suppression vector is six-layer enforcement.
- **Failure-mode catalogue (orchestrator-failure-patterns.yaml)** — when the orchestrator cannot recover, it escalates to `needs-human-attention` with explicit reason rather than silently retrying or silently giving up.
- **Long-running PR park** — `LongRunningPRBlocksWorker` mode parks the worker after 2h with `WorkerParked` event rather than silently letting the slot rot.

## Dependencies and Conflicts

### Depends On
- **Operator capacity for loud failures.** The framework assumes the operator is the technical-stewardship person who can absorb interventions (Vision §3); a less technical operator might be overwhelmed.
- **Hook integrity.** `set -euo pipefail` works only if the underlying scripts are well-engineered to abort cleanly; one silent-failure script in the chain defeats the assumption locally.
- **Observability tooling.** "You see everything" requires the operator-TUI / event-stream / merge-queue visibility surfaces to actually be present (RFC-0023).

### Conflicts With
- **`ai-sdlc--threat-model--one-ci-run-per-pr-is-the-cost-target`** — the framework wants ONE CI run per PR (cost), but also wants every gate to speak (loud failures may require multiple cycles). The reconciliation is the **draft-PR-until-attestation-complete** pattern (CI doesn't fire until the PR is ready) — loud failures during local execution don't burn CI cycles.
- **Pipelines that legitimately need `[skip ci]`** for fast-forwards or docs-only commits — AI-SDLC requires the paren-quoted-form workaround (`(skip ci marker)`) instead. This is friction by design.
- **Availability-first deployment models** generally — AI-SDLC's posture is incompatible with "keep moving, accept gaps."

### Related Patterns
- `ai-sdlc--organizational--pre-push-gate-load-bearing-order` — the `set -euo pipefail` discipline at the load-bearing surface
- `ai-sdlc--organizational--failure-pattern-playbook-state-machine` — `needs-human-attention` is the loud escalation, not silent retry
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` — the attestation gate that must fail loudly, not silently approve
- `ai-sdlc--organizational--merge-queue-rollup-single-required-check` — the single rollup check is the loud single point of failure rather than many silent partial passes

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push` — the discipline expressed as a guardrail
- `ai-sdlc--security-countermeasure--ci-skip-marker-gate` — the deterministic substring scan
- `ai-sdlc--failure-mode-countermeasure--signal-over-noise-golden-rule` — reviewer-side analog (reviewer says less, not silently more)
- All entries in the `failure-mode-countermeasure` cluster — each is a loud-failure recovery path rather than a silent retry

### Theory Linkage
This is the foundational **quality-theory** assumption: quality is *honest gating*, not pass-rate. It also serves the **threat-model** (environment-adversarial): the framework treats every silent-fallback affordance in the substrate (GitHub `[skip ci]`, shell scripts that continue past errors, fallback workflows that race, classifier branches that quietly skip work) as an adversarial surface to be sealed shut. The companion entry `silent-ci-suppression-is-the-worst-failure` is the most-load-bearing single instance; this entry captures the general posture that *makes* that instance load-bearing.
