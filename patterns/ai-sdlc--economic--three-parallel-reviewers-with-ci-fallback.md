# Pattern: Three Parallel Reviewers + CI-Side Fallback — Paid Rigor With Cost-Saver Escape

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `CLAUDE.md`
- **Lines**: Review attestations section
- **Quote**:
> **Attestation is required.** `/ai-sdlc execute` runs three reviewer subagents locally and writes a DSSE envelope to `.ai-sdlc/attestations/<sha>.dsse.json`. `verify-attestation.yml` posts `ai-sdlc/attestation: success/failure` (required status on `main` per AISDLC-193). Missing/invalid envelopes block merge. `ai-sdlc-review.yml`'s `Post Review Results` is the parallel review-tier required check (CI-side reviewers run when local attestation is missing as the cost-saver fallback).

### Additional Occurrences

**Framework report Quality Assurance Model item 1**:
> **Three parallel reviewers** (code, test, security) spawned by the `/ai-sdlc execute` slash command body in Step 7b. All Claude-side by default; the Codex `code-reviewer-codex` + `test-reviewer-codex` variants enable cross-harness independence. All four return the same `{approved, findings, summary}` envelope so Step 8 aggregation is harness-agnostic.

**`docs/operations/cross-harness-review.md` lines 68-78** — Cost/latency comparison shows the three reviewers run at roughly:
- `code-reviewer` (Claude Sonnet 4): 30-90s, ~$0.01-0.05
- `test-reviewer` (Claude Sonnet 4): 30-90s, ~$0.01-0.05
- `security-reviewer` (Claude Opus 4): 60-180s, ~$0.05-0.20

Three parallel reviewers cost ~$0.07-0.30 per PR.

**`.github/workflows/ai-sdlc-review.yml`** — The CI-side fallback. Runs the three-reviewer fan-out from GitHub Actions when local attestation isn't present (e.g., external-contributor PRs that don't have the plugin installed locally).

**Agent file frontmatter** — `security-reviewer.md` line 6-9:
```yaml
tools: [Read, Grep, Glob]
disallowedTools: [Bash, Edit, Write, AgentTool]
```
Security reviewer has *no Bash access* — stricter than the other reviewers, reflecting threat model.

## Pattern Description

AI-SDLC's review layer is a **paid-rigor pattern with a cost-saver fallback**. The framework spends significant per-PR cost to run three structurally-distinct reviewer subagents (`code-reviewer`, `test-reviewer`, `security-reviewer`) in parallel on every code-touching PR, with each reviewer producing a structured `{approved, findings, summary}` envelope that gets cryptographically bound into a DSSE attestation. But it also accepts that not every PR will have local-attestation availability (external contributors don't have the plugin installed, some CI contexts can't sign), so the framework ships a **CI-side fallback** (`ai-sdlc-review.yml` posts `Post Review Results`) that runs the same three reviewers from GitHub Actions when local attestation is missing.

The cost-quality calculus has three layers:

1. **Tier 1 (local attestation, preferred)** — Operator runs `/ai-sdlc execute` on their machine; the three reviewers run locally via subscription; the DSSE envelope is signed with the operator's ed25519 key; `verify-attestation.yml` posts `ai-sdlc/attestation: success` based on the envelope. Cost: subscription-amortised (effectively zero marginal); reviewer outputs bound to operator identity.

2. **Tier 2 (CI fallback)** — No local envelope present; `ai-sdlc-review.yml` fires on the PR, runs the three reviewers from CI using API-key billing, posts `Post Review Results`. Cost: ~$0.07-0.30 per PR in metered API spend; reviewer outputs not cryptographically bound to operator identity but recorded in the CI run.

3. **Tier 3 (docs-only short-circuit)** — Docs-only changesets bypass the reviewer fan-out entirely (per the `docs-only-pipeline-short-circuit` pattern). Cost: zero reviewer spend.

The framework's quality target is "at least one of Tier 1 or Tier 2 produces reviewer signoff on every code-touching PR." The "cost-saver" framing is explicit in CLAUDE.md: "CI-side reviewers run when local attestation is missing as the cost-saver fallback" — the *preferred* path is local-attestation (subscription-amortised), and CI is the fallback that costs real API spend.

## Underlying Theory

The framework's implicit claim: **three structurally-distinct reviewer perspectives running in parallel produce meaningfully more findings than a single combined reviewer or a single perspective**. The three reviewers have different system prompts, different tool grants, different threat models:

- `code-reviewer` — bugs, logic errors, code quality; full Bash access for diff investigation
- `test-reviewer` — test coverage, test quality, edge cases; full Bash access; explicit "defer to codecov for percentages"
- `security-reviewer` — OWASP-style vulnerabilities; **no Bash access** (the threat model treats security review as Read-only); explicit trusted-input / untrusted-input boundary

The structural distinction is load-bearing: security review specifically forbids Bash to prevent prompt-injection-to-RCE paths (the security reviewer reads diffs and may encounter untrusted content from issue bodies; forbidding Bash means the reviewer can't be tricked into executing commands from inside the diff). The framework pays the cost of three reviewers because the *kind* of review each does cannot be merged.

The cost being spent: ~$0.07-0.30 per code PR in Tier 2 (API-key billing); subscription-amortised compute in Tier 1; integration cost of the four agent definitions + Codex bridge variants + parallel-dispatch infrastructure.

The cost being saved: bugs that would otherwise reach production. The framework's bet is that three parallel reviewers catch a non-trivial fraction of bugs that a single reviewer would miss — the reviewers have non-overlapping coverage by design.

The risk being taken: per-PR cost can be substantial (especially on Tier 2); reviewer agents may produce false positives that cost operator attention to dismiss. The framework hedges with the `review-policy.md` "Golden Rule: When in doubt, approve with a suggestion — do not request changes" (which lowers the false-positive rate by design) and with the docs-only short-circuit (which avoids reviewer spend on work that doesn't benefit).

## Mechanism

### Structure
1. PR is being prepared (Tier 1) or PR opens (Tier 2)
2. **Tier 1**: `/ai-sdlc execute` Step 7b spawns `code-reviewer`, `test-reviewer`, `security-reviewer` in parallel via `Agent(...)`; each returns `{approved, findings, summary}`
3. Step 8 aggregates verdicts; if any reviewer has critical/major findings, Step 9's iteration loop fires (up to 2 dev-fix rounds)
4. Step 10 signs DSSE envelope binding the three verdicts to the head SHA
5. **Tier 2 fallback**: if no envelope present, `ai-sdlc-review.yml` runs the same three reviewers from GitHub Actions; posts `Post Review Results`
6. The single rollup gate (`ai-sdlc/pr-ready`) treats either `ai-sdlc/attestation: success` (Tier 1) OR `Post Review Results: success` (Tier 2) as the review-tier signal

### Enforcement
- `requiresIndependentHarnessFrom: implement` on each reviewer agent's frontmatter (per cross-harness pattern)
- DSSE attestation binds reviewer identity (ed25519-signed) and reviewer verdict to the head SHA
- Three reviewers are *always* spawned in parallel (Step 7b is `spawnParallel`, not sequential) — the cost is paid for latency reduction, not avoided
- Security reviewer's `disallowedTools: [Bash]` is enforced at the tool-grant layer
- `docs-only-pipeline-short-circuit` skips the fan-out entirely for docs-only changesets

### Variations
- **Default**: three Claude reviewers (one Opus for security, two Sonnet for code+test)
- **Cross-harness**: code-reviewer-codex + test-reviewer-codex variants for Claude-developed PRs (security stays Claude Opus)
- **CI fallback** runs the same three reviewers from GitHub Actions
- **Docs-only**: skip the fan-out entirely; transient auto-approved verdict synthesised by the pre-push hook

## Cross-References

### Relies On Assumptions
- Three structurally-distinct reviewer perspectives have non-overlapping coverage
- Parallel dispatch produces latency savings worth the orchestration cost
- The Tier 1 → Tier 2 fallback covers the operator-installed-plugin vs. external-contributor distinction
- Reviewer false-positives are manageable via the "Golden Rule" prompt calibration

### Protected By Interceptions
- `requiresIndependentHarnessFrom: implement` (cross-harness pattern)
- Security reviewer's `disallowedTools: [Bash]` (prompt-injection-to-RCE defense)
- `review-policy.md` Golden Rule (lowers false-positive rate)
- `review-principles.md` 7 durable principles (calibrates severity, evidence-first reasoning)
- DSSE attestation (cryptographic binding of reviewer verdict to PR content)

### Composes With Patterns
- `ai-sdlc--economic--cross-harness-review-as-paid-diversity` (the reviewer-harness diversity layered on top of perspective diversity)
- `ai-sdlc--economic--docs-only-pipeline-short-circuit` (the cost-saver for the cases where reviewer spend has no signal)
- `ai-sdlc--economic--subscription-vs-api-key-billing-routing` (Tier 1 vs. Tier 2 maps to subscription vs. API-key)
- `ai-sdlc--economic--single-rollup-gate-cognitive-load` (the rollup that accepts either Tier 1 or Tier 2 review signal)

### Instances Across Frameworks
- **BMAD**: three-layer-adversarial-review — same instinct (three perspectives), single LLM family.
- **Claude Code**: three-layer-post-implementation-review — same instinct, single LLM family.
- **PRD-Taskmaster**: three-layer-verification-stack — same instinct, single LLM family.
- AI-SDLC distinctive in (a) cryptographically binding the three verdicts via DSSE, (b) shipping a CI-side fallback explicitly framed as a cost-saver, and (c) the security-reviewer's no-Bash constraint (a structural reflection of the OWASP threat model that other frameworks don't enforce at the tool-grant layer).

### Theory Linkage
This pattern is central to AI-SDLC's **quality-theory** — quality means "three independent reviewer perspectives agreed via cryptographically-bound verdicts." It also engages **error-theory** — the three reviewers each defend against a different class of error (logic bugs, test gaps, security vulns), so the failure mode this pattern guards against is *correlation* in reviewer judgment.

## Economic Attributes
- **Cost Tier**: medium-to-high (~$0.07-0.30 per code PR on Tier 2; subscription-amortised on Tier 1; zero on docs-only short-circuit)
- **When to Skip**: Docs-only changesets skip the fan-out entirely. External contributors who don't have the plugin installed automatically fall back to CI-side (cost-saver, but still pays the API spend).
- **Tradeoff**: Gained — three structurally-distinct reviewer perspectives running in parallel; latency reduction via parallel dispatch; CI-side fallback for external contributors; security-reviewer threat model enforced at tool-grant layer. Sacrificed — per-PR cost (especially Tier 2); reviewer agents may produce false positives that cost operator attention; integration complexity (four agent definitions + two Codex variants + parallel-dispatch + DSSE binding + CI fallback). Risked — reviewer agents may have correlated blind spots within a model family (the framework hedges with the cross-harness pattern); cost can be substantial at scale on Tier 2 (the framework hedges by preferring Tier 1 + the docs-only short-circuit).
