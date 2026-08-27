# Assumption: The Default User Is a Solo Developer or Small Team, Not an Enterprise Workflow

## Metadata
- **Framework**: OpenSpec
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 28-34
- **Quote**:
> ```text
> → fluid not rigid
> → iterative not waterfall
> → easy not complex
> → built for brownfield not just greenfield
> → scalable from personal projects to enterprises
> ```

### Supporting Evidence
- **File**: README.md, lines 134-140 — competitive framing: "**vs. Spec Kit** (GitHub) — Thorough but heavyweight. Rigid phase gates, lots of Markdown, Python setup. OpenSpec is lighter and lets you iterate freely. **vs. Kiro** (AWS) — Powerful but you're locked into their IDE and limited to Claude models. OpenSpec works with the tools you already use." OpenSpec positions itself against enterprise/IDE-tied alternatives.
- **File**: docs/concepts.md, line 54 — "Workspace support is under active development and is not ready for use yet. Do not build external automation, integrations, or long-lived workflows on top of workspace behavior" — explicitly excludes enterprise multi-repo workflows from the current shipping product.
- **File**: WORKSPACE_REIMPLEMENTATION_DIRECTION.md, line 446-448 — "The workspace should feel like OpenSpec's normal workflow stretched across multiple repos, not a second product with its own lifecycle." Multi-repo is a *future* extension of solo-style flow, not a separate enterprise product.
- **File**: README.md, line 165-168 — "**Small fixes** — Bug fixes, typo corrections, and minor improvements can be submitted directly as PRs. **Larger changes** — For new features, significant refactors, or architectural changes, please submit an OpenSpec change proposal first" — a 2-tier contribution model fits a small project, not an enterprise ticketing flow.
- **File**: README.md, line 187-192 — telemetry is opt-out, anonymous, "Automatically disabled in CI" — protects single-user privacy and avoids polluting team data.

## The Assumption

OpenSpec's primary user is a solo developer or small team — one human coordinating one or a few coding agents on a single repository. The framework's slogans ("easy not complex", "fluid not rigid", "no phase gates"), its competitive framing against heavyweight Spec Kit and IDE-locked Kiro, and its 2-tier PR/proposal contribution model all point to this user shape. Enterprise-style multi-repo coordination is explicitly under development and explicitly *not yet shipped* (workspace support is gated by a "do not build automation on top" warning).

## Why This Is an Assumption

A framework targeting enterprises would invest in: (a) role-based access controls on artifacts, (b) audit logging tied to identity, (c) phase-gated approvals with multi-reviewer support, (d) workflow integration with ticketing systems (Jira, Linear), (e) prescribed branching/release strategies. OpenSpec has none of these. The "scalable from personal projects to enterprises" slogan is aspirational — the present tense reality is that OpenSpec is optimized for the solo developer case, with enterprise scale attempted via the still-prototype workspace concept.

## Implications

(1) **Trust model is "self".** Combined with `open-spec--user-interaction--user-as-final-selector.md`, OpenSpec assumes the user can be trusted to make all selection and quality decisions because they ARE the team. There is no "another reviewer must approve" mechanism. (2) **Conflict resolution is light.** The known data-loss bug in parallel merge is *much* less catastrophic if a single developer is sequencing changes themselves; it gets dangerous when multiple agents/humans archive simultaneously, which OpenSpec doesn't really anticipate at the protocol level. (3) **Telemetry is privacy-first.** Anonymous, command-name-only, CI-disabled — a small-user defaults posture, not an enterprise data-warehouse posture. (4) **No notion of "approver" vs "implementer".** Spec Kit's constitution-check model anticipates separation of architectural review from implementation; OpenSpec collapses both into "the user". (5) **Verify is non-blocking** — appropriate for self-trusting developers, inappropriate for compliance-driven shops. (6) **Workspace planning is under-spec'd** — `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` is openly a design doc, not a shipping feature.

## Dependencies and Conflicts

### Depends On
- A single-source-of-intent model (the user knows what they meant).
- The user has authority to make all decisions including warnings dismissals.
- Solo or small-team usage where one person can hold the artifact graph in their head.

### Conflicts With
- spec-kit's heavier governance model with constitution and per-phase gating — better suited to teams with separate spec-author and implementer roles.
- BMAD's persona-driven multi-agent topology where named agents represent role separation.
- Enterprise coding-platform integrations (e.g., Kiro's IDE-tied model the README explicitly disowns).

### Related Patterns
- 2-tier contribution model (small fix vs proposal-first)
- User-as-quality-gate (verify non-blocking, archive warn-not-block)
- Privacy-first telemetry (`OPENSPEC_TELEMETRY=0` / `DO_NOT_TRACK=1`)

### Related Interceptions
- Multi-repo workspace warning ("not ready for use yet... Do not build external automation") is itself an anti-misuse interception aimed at premature enterprise adoption.

### Theory Linkage
- Strongly supports an Autonomy Theory toward `graduated-autonomy` *for the user*: the user is trusted with all decisions, but the agent is not.
- Reinforces a Specification Theory toward `collaborative-discovery` over `formal-translation`: solo workflows favor iterative refinement over heavy upfront formalism.
- Connects to a Quality Theory toward `outcome-correct`: small teams care about whether the thing works, not about ceremony compliance.
