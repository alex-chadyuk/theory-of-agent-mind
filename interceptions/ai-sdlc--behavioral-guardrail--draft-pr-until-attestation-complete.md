# Interception: Draft-PR Until Reviewers + Attestation Complete (AISDLC-218)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: 1-CI-per-PR violation via early ready-state — agent opens the PR as ready-for-review BEFORE reviewers + attestation complete, triggering CI run #1 against a state that's destined to be modified, then CI run #2 fires when attestation chore commit lands
- **Delivery Mechanism**: prompt-text mandate ("always open as **draft**") in developer.md + execute.md + structural enforcement via `gh pr ready` only at Step 13
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 32, 156
- **Quote**:
> 4. **Opened a pull request as DRAFT via `gh pr create --draft` and captured the PR URL** (AISDLC-218: draft PRs prevent CI from firing before reviewers + attestation sign complete — `gh pr ready <number>` flips it to ready-for-review as the final step of `/ai-sdlc execute`, triggering CI exactly once on the fully-signed state)

- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 19
- **Quote**:
> > **AISDLC-218 — 1 CI run per PR.** Prior to this change, opening the PR before reviewers completed triggered CI run #1 (failing verify-attestation), then the attestation chore commit triggered CI run #2. The fix: the developer opens the PR as a **draft** (`gh pr create --draft`). Reviewers run + attestation signs while still draft. Step 13 calls `gh pr ready` to flip draft→ready_for_review, which triggers CI exactly once on the fully-signed, reviewer-approved state. ~50% CI-minute reduction per PR.

## The Interception

### Trigger
The agent's PR-creation step. The default `gh pr create` (without `--draft`) would open as ready-for-review, immediately triggering CI workflows that rely on `pull_request: types: [opened, synchronize, reopened, ready_for_review]`.

### Redirect
Always pass `--draft` to `gh pr create`. The flip-to-ready step is reserved for `/ai-sdlc execute` Step 13 — AFTER reviewers have finished AND the attestation envelope has been signed AND the chore commits have landed.

### Mechanism
Prompt-level mandate enforced verbally:
- `developer.md` Definition of Done step 4 explicitly says `--draft`.
- `execute.md` AISDLC-218 explainer block at the top of the slash command.
- Step 13 of `execute.md` is the only place `gh pr ready` is called.

The economic framing — "~50% CI-minute reduction per PR" — is part of the prompt itself, giving the agent reason to comply beyond rule-following.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent opens PR as ready. CI workflows fire immediately:
- `ai-sdlc-review.yml` runs reviewers (fine, but operator-paid).
- `verify-attestation.yml` runs and fails (no envelope yet).
- Reviewer subagents complete, attestation chore commit lands → CI fires again on the new SHA.
- Net: 2x CI runs per PR, first one always failing, operator sees red checks transiently.

### How Common Is This Failure
The framework attributes ~50% CI-minute waste to this single failure pattern pre-AISDLC-218. Every PR was affected.

### Model Specificity
General. `gh pr create` without `--draft` is the most-trained command form; agents will reach for it by default.

## Layering

### Layer Depth
First-order with structural support. Meta-layered with:
- The `gh pr ready` call being SOLELY at Step 13 of the slash command — agent doesn't have direct access to "make this ready" elsewhere.
- The attestation verifier rejects PRs without a valid envelope, providing a downstream check.

### Related Interceptions
- `ai-sdlc--priority-override--pr-ready-only-at-step-13` — the orchestration timing
- `ai-sdlc--failure-mode-countermeasure--ci-cycle-economic-framing` — the cost-articulation
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the structural backstop

### Guards Pattern
Guards the 1-CI-per-PR economic pattern. Reinforces the cost-quality-tradeoff economic-theory commitment.

### Based On Assumption
Reducing CI minutes is a first-class quality dimension; structural changes that compound to 50% reduction are worth the prompt complexity.

## Effectiveness

### Evidence of Effectiveness
- Quantified savings: ~50% CI minute reduction.
- Multiple reinforcement surfaces (developer.md, execute.md, CLAUDE.md "1-CI-per-PR" framing).
- Coordinated with the `auto-enable-auto-merge.yml` workflow which only fires once the PR is ready.

### Potential Weaknesses
- Verbal mandate, not structural. An agent that forgets `--draft` opens a ready PR. There's no automated check that catches `gh pr create` without `--draft`.
- The attestation chore commit still adds a second commit to the PR, but the queue-rebase strategy collapses them at merge time.

### Comparable Approaches
Unique within the analyzed frameworks. AI-SDLC is the only framework to articulate "1 CI run per PR" as a target economic metric and to structurally enforce it via the draft → ready pipeline.

## Theory Linkage

Anchors **economic-theory** in the cost-quality-tradeoff direction: CI minutes are treated as a first-class quality dimension. Supports **quality-theory** in the outcome-correct direction: success is "PR merges cleanly with 1 CI run" not "PR opens fast."
