# Interception: Off-Platform PR Evidence Contract (CI Gate)

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: security-countermeasure
- **Target Failure Mode**: Pull requests merged into the framework's repository without the org-wide evidence policy enforced. Specifically defends against (a) PRs lacking required evidence/artifacts, (b) PRs from contributors who could otherwise bypass org review processes, (c) consistency drift in PR quality.
- **Delivery Mechanism**: structural-constraint (GitHub Actions reusable workflow)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/.github/workflows/pr-evidence-contract.yml`
- **Lines**: 1-15 (whole file)
- **Quote**:
> name: PR Evidence Contract
>
> on:
>   pull_request_target:
>     types: [opened, edited, synchronize, reopened, ready_for_review]
>
> permissions:
>   contents: read
>   issues: write
>   pull-requests: write
>
> jobs:
>   pr-evidence-contract:
>     uses: anombyte93/.github/.github/workflows/pr-evidence-contract.yml@main
>     permissions:
>       contents: read
>       issues: write
>       pull-requests: write

## The Interception

### Trigger
Triggered by GitHub on PR lifecycle events: `opened`, `edited`, `synchronize`, `reopened`, `ready_for_review`. The trigger is `pull_request_target` (not `pull_request`), meaning the workflow runs in the context of the *base* repository with access to repository secrets — typical for trusted org-level checks that need privileged context.

### Redirect
The actual contract logic is at `anombyte93/.github/.github/workflows/pr-evidence-contract.yml@main` — an off-repo, org-level reusable workflow. The local file is a **redirect to that contract**: it does not contain the contract's logic; it imports and applies it.

The reusable workflow's behaviour is opaque to this analysis (the file is not in this repo). What the local file *does* tell us:
- Permissions granted: `contents: read`, `issues: write`, `pull-requests: write`.
- Lifecycle hooks: any state change on a PR.
- Trigger model: `pull_request_target` — privileged context.

The contract presumably enforces some combination of: required PR description fields, required reviewer sign-off, required test artifacts, required evidence (logs, screenshots, links), reviewer assignment, label requirements. The exact policy is org-side.

### Mechanism
**Off-platform structural enforcement**:

1. The local YAML file is itself the *interception trigger* — its presence in `.github/workflows/` activates the GitHub Actions runner for every PR event.
2. The reusable workflow at `anombyte93/.github` is the *interception logic* — encapsulated outside this repo, version-controlled at `@main`.
3. The granted permissions (`issues: write`, `pull-requests: write`) suggest the contract can post comments, request changes, label PRs, or block merges — typical PR-gating behaviours.

This is a **CI-time interception**, not a runtime interception against the agent. It targets the *contributor* (human or agent acting as contributor) and the *repository's merge integrity*, not the framework's runtime behaviour.

## Failure Mode Analysis

### What Goes Wrong Without This
**Without an org-wide PR contract**: PR quality varies by reviewer. Required artifacts may be omitted. Evidence policies may be inconsistently applied. Specifically for an agentic-framework repo: PRs from the framework's own automation could merge without the human-side evidence the contract requires.

**Specific to the framework's context**: PRD-Taskmaster's `pr-evidence-contract.yml` exists in a repo that itself runs autonomous-execution workflows (the framework dogfoods its own approach — `.taskmaster/docs/prd.md` is its own dogfood PRD). Without the contract, an autonomous run could open PRs that satisfy the framework's internal validation (PRD validated, tests passed) but lack the org-side evidence (reviewer sign-off, traceability links). The contract bridges this gap.

### How Common Is This Failure
Common in any organisation that wants policy-as-code applied uniformly. The pattern of "import a reusable workflow from `<org>/.github`" is GitHub's canonical idiom for org-wide policy.

### Model Specificity
N/A — this is a CI-time gate, not an LLM-time gate. It applies to any contributor (human, agent, or hybrid).

## Layering

### Layer Depth
**Out-of-band interception**. This is the only interception in the framework that operates *outside the agent's runtime context*. All other interceptions fire during PRD generation or autonomous execution; this one fires after the agent has produced a PR.

It is layered with the framework's runtime interceptions in a sequence:
- **Runtime layer**: vague-language scan, NEEDS_WORK gate, retry-once-then-skip, USER-TEST cadence (catches issues during agent work)
- **Out-of-band layer**: PR evidence contract (catches issues at submission)

### Related Interceptions
- (Indirectly) `prd-taskmaster--behavioral-guardrail--never-do-eight-item-list` item 8: "Force push to main/master" — both protect repository-level integrity, but this contract enforces it at CI level rather than as a runtime norm.
- `prd-taskmaster--security-countermeasure--auto-generated-security-checklist` — sibling security-side interception, but operating at codebase level rather than PR level.

### Guards Pattern
- `review-gate` organizational pattern — CI-side enforcement of human review
- `commit-discipline` behavioral pattern — particularly the merge-discipline subset
- `quality-gate` (cross-cutting) — quality enforcement at submission boundary

### Based On Assumption
- `prd-taskmaster--user-interaction--organisation-has-shared-pr-policy` — assumes the framework runs under an org with `<org>/.github` reusable workflows
- `prd-taskmaster--threat-model--unenforced-pr-policy-as-quality-risk`
- `prd-taskmaster--agent-capability--platform-capability-github-actions` — assumes GitHub Actions is the CI substrate

## Effectiveness

### Evidence of Effectiveness
**Cannot be assessed from this repo alone.** The contract logic lives at `anombyte93/.github/.github/workflows/pr-evidence-contract.yml@main` and is not part of this analysis scope. We can observe:

- **The interception exists** — the local trigger file is present and configured for PR lifecycle events.
- **Permissions are scoped** — `contents: read` (no write), `issues: write`, `pull-requests: write`.
- **The trigger uses `pull_request_target`** — privileged context indicates the contract may need access to repo-side secrets or labels.

The actual effectiveness requires examining the off-repo contract.

### Potential Weaknesses
- **Off-repo dependency**: the contract's behaviour can change without this repo's awareness. A pin to a specific commit (`@<sha>`) rather than `@main` would harden against drift but reduce policy coverage.
- **`pull_request_target` privilege**: this trigger is more privileged than `pull_request` and is occasionally a vector for malicious PRs to gain access to secrets if the workflow checks out PR-side code. The local file does not check out PR code — only delegates to the reusable workflow — so the risk is bounded by the org-side workflow's behaviour.
- **No fall-back if the org workflow is unavailable**: if `anombyte93/.github` is moved/renamed/private, every PR would error or skip the contract.
- **Single point of policy**: all PR policy enforcement happens at this one workflow; if it is mis-configured, the framework's PR review baseline is silently weakened.
- **No observability from this repo**: a human reviewer here cannot see the contract's rules without navigating to the org repo.
- **Off-repo contract cannot be analysed by this meta-think pass** — the framework's full security posture requires examining the org-side repo.

### Comparable Approaches
- BMAD has no off-platform CI gate.
- Spec Kit, OpenSpec do not include CI gating.
- Claude Code itself ships no per-repo CI gates (it is a CLI, not a framework that bundles GitHub Actions).
- Get-Shit-Done has runtime-side prompt-injection scanning but no CI-side equivalent.
- The "redirect to org-wide reusable workflow" pattern is GitHub-canonical and shared by many production-grade repos.

## Note on Analysability

**This entry documents an interception whose logic cannot be analysed from this repo.** The local file is a stub that imports an off-repo reusable workflow. The interception's *existence* is evidence in itself — the framework authors decided the framework's repo needed a CI-side evidence gate — but the interception's *content* lives elsewhere. Future meta-think passes should consider whether to clone `anombyte93/.github` to extract the contract's actual rules; for this pass, the existence-of-trigger is the catalogued finding.

The Phase 1 framework report flagged this as an off-repo dependency. This interception entry preserves the flag and expands on what the local file alone reveals.
