# Assumption: Silent CI Suppression Is the Worst Failure Mode

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 135-136
- **Quote**:
> 7. **Never write GitHub Actions CI-skip magic tokens into commit messages.** GitHub Actions parses five literal substrings — `[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]` — case-insensitively, and SUPPRESSES every workflow on commits that carry any of them. That silently disables AI-SDLC's verify-attestation and ai-sdlc-review in one stroke.

### Supporting Evidence
- **File**: `ai-sdlc/VISION.md`, §7 Anti-patterns table
> | "Silent fallback when the gate fails" | Faithful gating is non-negotiable; if a gate fails, the framework MUST surface it |

- **File**: `ai-sdlc/VISION.md`, §4
> Honest failure modes — when the framework cannot complete a contract, it surfaces that clearly with quarantined work preserved (no silent abandonment).

- `.husky/pre-push` enforces no-skip-ci-marker via `scripts/check-skip-ci-marker.sh` AND has `set -euo pipefail` to surface any gate failure as a hard fail.

## The Assumption

AI-SDLC explicitly models *silent gate suppression* as the worst-class failure — worse than loud failures, worse than incorrect behaviour, worse than an agent making a mistake. The framework's stated commitment in Vision §4 ("Honest failure modes — when the framework cannot complete a contract, it surfaces that clearly") and Vision §7 ("Silent fallback when the gate fails: Faithful gating is non-negotiable") makes this explicit. The specific case (CI-skip magic tokens silently disabling workflows) is treated as load-bearing enough to merit four-layer defence.

## Why This Is an Assumption

The alternative is to optimise for *availability* over *audit-correctness* — silent fallbacks keep the pipeline moving but leave a gap in the audit trail. AI-SDLC explicitly prefers the opposite trade-off: it would rather a gate fail loudly and require operator intervention than silently pass and leave doubt. The framework names "silent fallback" as an anti-pattern in Vision §7 — making this an architectural-level position, not just a coding hygiene issue. The `[skip ci]` rule is the concrete instance: a single substring in a commit body silently disables every workflow, which would defeat the framework's gate-based architecture invisibly.

## Implications

- `scripts/check-skip-ci-marker.sh` is a deterministic pre-push gate against the five CI-skip substrings.
- The legacy AISDLC-87 attestor-bot's `[skip ci]` commits are *explicitly exempted* by the gate so historical replays don't break — but no new such commits are produced.
- The retired `ai-sdlc-review-docs-only.yml` / `verify-attestation-docs-only.yml` workflows are documented in CLAUDE.md as having "caused CANCELLED races on the merge queue" — silent cancellations were treated as the failure mode to fix.
- The framework's Vision §4 elevates "honest failure modes" to a framework contract — adopter promise: gates always speak.
- `set -euo pipefail` in `.husky/pre-push` ensures any sub-script failure aborts the hook chain (no silent continuation past a failed gate).

## Dependencies and Conflicts

### Depends On
- The `set -euo pipefail` discipline being applied to every pre-push and CI script.
- The `check-skip-ci-marker.sh` substring list being exhaustive (the framework asserts these are the 5 GitHub Actions skips).

### Conflicts With
- Pipelines that use `[skip ci]` legitimately (docs-only commits, fast-forwards, etc.) — AI-SDLC requires the paren-quoted-form workaround instead.

### Related Patterns
- Faithful-gating-non-negotiable pattern.
- Multi-layer detection (substring scan + paren-quoted workaround + AISDLC-87 exemption).
- Anti-pattern named in Vision §7 (silent fallback).

### Related Interceptions
- `check-skip-ci-marker.sh` deterministically blocks pushes containing magic tokens.
- The `set -euo pipefail` directive is itself an interception against silent script failures.
- Documentation in CLAUDE.md explicitly tells the operator to use the paren-quoted workaround.

### Theory Linkage
Linked to the **threat-model** (environment-adversarial): the framework models the CI substrate as having a quirky "silently skip" affordance that an agent or operator might trip into, and pre-empts it. Linked to the **quality theory**: faithful, observable failure IS quality — silent passes are worse than honest fails.
