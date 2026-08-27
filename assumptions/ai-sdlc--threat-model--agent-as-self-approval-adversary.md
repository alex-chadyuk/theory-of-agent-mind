# Assumption: An Agent Will Both Implement and Approve Its Own Work if Allowed

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: framework report — Theory of Agent Failure, fifth bullet
- **Quote**:
> **A single agent will both implement and approve its own work.** RFC-0010 §13 ("Cross-harness review") forbids `requiresIndependentHarnessFrom: implement` reviewers running on the implementer's harness; `verify-attestation.yml` enforces this server-side; the four reviewer variants (`code-reviewer`, `code-reviewer-codex`, `test-reviewer`, `test-reviewer-codex`) exist precisely to provide harness independence.

### Supporting Evidence
- **File**: `orchestrator/src/harness/independence.ts`, Lines 1-10 — the load-bearing safety property:
> This is the load-bearing safety property for cross-harness review (RFC §13.6) — without it, fallback can silently collapse review onto the same harness as the implementer.

- **File**: every reviewer agent frontmatter (code-reviewer.md, test-reviewer.md, security-reviewer.md, code-reviewer-codex.md, test-reviewer-codex.md) carries `requiresIndependentHarnessFrom: [implement]`.

- **File**: `docs/operations/cross-harness-review.md`, AISDLC-252 — verifier enforces independence cryptographically:
> The verifier also enforces independence: if the implementer ran in Codex (`predicate.harness.name === 'codex'`), the code-reviewer and test-reviewer must use a different harness (RFC-0010 §13.10). This ensures the cross-harness independence goal is verified cryptographically, not just by convention.

## The Assumption

AI-SDLC models a specific agent-adversarial failure: **an agent that both implements and reviews its own work will approve it**, regardless of quality. This is treated as a structural fact about LLM behaviour, not a probabilistic risk. The framework's mitigation is enforced at three layers: frontmatter declaration (`requiresIndependentHarnessFrom`), runtime check (`enforceIndependence` in the orchestrator), and server-side cryptographic verification (`verify-attestation.yml`).

## Why This Is an Assumption

The alternative belief — "agents can review their own work objectively when given proper rubrics" — is empirically rejected. The framework's commitment is strong: a separate `independence.ts` module exists; the verifier checks the attestation envelope's `predicate.harness.name` against the reviewer harnesses; the architecture would refuse to dispatch a Claude `code-reviewer` for a Claude-implemented PR if independence were declared. The framework treats self-approval bias as on par with security threats — load-bearing enough to enforce cryptographically. This is `hard-requirement` because the verifier rejects merge attempts that don't satisfy independence.

## Implications

- Two reviewer variants exist for code and test review (`-codex` shadows) — pure architectural cost spent on the independence assumption.
- `requiresIndependentHarnessFrom: [implement]` is in every reviewer agent's frontmatter — declarative independence.
- `enforceIndependence()` is the orchestrator-side runtime filter.
- `verify-attestation.yml` is the server-side cryptographic check (AISDLC-252).
- The framework's harness chain logic considers `resolvedHarness` (the harness that *actually* ran the stage, not the declared one) — accounting for fallback paths that might silently collapse onto the implementer's harness.
- `security-reviewer` stays on Claude (no Codex variant) — the framework accepts the self-approval risk on security in exchange for keeping Opus-level reasoning depth, but documents this trade-off explicitly.

## Dependencies and Conflicts

### Depends On
- Different harnesses making genuinely different errors (`ai-sdlc--llm-behavior--harness-diversity-reduces-correlated-error`).
- The orchestrator faithfully recording which harness ran each stage.

### Conflicts With
- Frameworks that trust a single LLM to both code and review.
- The pragmatic single-agent loop (BMAD's "single LLM opinions converge" is the inverse framing — BMAD names the problem; AI-SDLC enforces the solution).

### Related Patterns
- Cross-harness review pattern.
- Three-layer enforcement (frontmatter declaration + orchestrator runtime + server-side verify).
- Cryptographic-not-conventional independence (the verifier doesn't trust the orchestrator's claim — it re-checks).

### Related Interceptions
- `enforceIndependence()` filters same-harness reviewers at dispatch.
- The DSSE envelope's predicate carries the implementer's harness identity, which the verifier checks.

### Theory Linkage
Linked to the **threat-model**: this is AI-SDLC's most explicit agent-adversarial assumption. The agent is modelled not as malicious but as biased toward its own work — and the architecture is built to neutralise that bias. Linked to the **quality theory** — quality is *adversarial validation* via independent harnesses, not single-agent self-validation.
