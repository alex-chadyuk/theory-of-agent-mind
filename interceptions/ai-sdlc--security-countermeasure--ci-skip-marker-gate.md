# Interception: CI-Skip Marker Pre-Push Gate (`[skip ci]` Token Poisoning)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Workflow suppression via commit-message poisoning — agent (intentionally or accidentally) includes `[skip ci]` (or any of 5 magic substrings) in a commit body; GitHub Actions silently skips every workflow on that commit, disabling verify-attestation and ai-sdlc-review
- **Delivery Mechanism**: `scripts/check-skip-ci-marker.sh` pre-push hook scans commit messages for the 5 magic tokens; rejects with detailed remediation
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/check-skip-ci-marker.sh
- **Lines**: 60-64
- **Quote**:
> # The five magic tokens GitHub Actions parses in commit messages.
> # Source: https://docs.github.com/en/actions/managing-workflow-runs/skipping-workflow-runs
> # We scan the LITERAL bracketed forms, case-insensitive (GitHub matches
> # case-insensitively per the docs).
> TOKENS_REGEX='\[skip ci\]|\[ci skip\]|\[no ci\]|\[skip actions\]|\[actions skip\]'

- **Lines**: 119-142
- **Quote**:
> echo "ERROR: commit $sha contains a CI-skip magic token (AISDLC-88)."
> echo ""
> echo "  Author:  $author"
> echo "  Subject: $subject"
> echo ""
> echo "  Offending tokens (one of):"
> ...
> echo "  GitHub Actions parses these literal substrings and SUPPRESSES"
> echo "  every workflow on the commit. Half of the AI-SDLC governance"
> echo "  (verify-attestation, ai-sdlc-review) is workflow-driven — a"
> echo "  leaked token silently disables it."

## The Interception

### Trigger
`git push` from any worktree. The hook scans every commit in the push range for the 5 literal substrings (case-insensitive).

### Redirect
Reject the push with a detailed error message:
- Names the offending commit SHA, author, subject.
- Enumerates the matched tokens.
- Explains the consequence (workflow suppression).
- Recommends the paren-quoted alternative form (e.g., `(skip ci marker)` instead of `[skip ci]`).
- Notes that backtick-wrapping does NOT defeat the parser.
- Documents the override: `AI_SDLC_SKIP_MARKER_GATE=1 git push` (discouraged).

### Mechanism
Bash regex scan. The script also implements a legacy-bot-author exemption: commits authored by `ai-sdlc-ci-attestor[bot]` with subject `chore(ci): sign review attestation` are allowed (these are historical chore commits that auto-rebase replays). The exemption is documented as dead-code-target-for-removal once in-flight PRs cycle through.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent writes a commit body explaining the rebase recovery process: "...this fix lets us handle the `[skip ci]` token correctly..." The agent didn't intend to trigger anything — but GitHub Actions parses the substring and suppresses all workflows on the commit. `verify-attestation.yml` doesn't run. `ai-sdlc-review.yml` doesn't run. The PR has no signal from the governance gates. Operator must intervene.

### How Common Is This Failure
Provenance: AISDLC-88 was created in response to observed `[skip ci]` poisoning. The framework treats it as a real threat surface that easily slips through prompt-level "don't write that token" guidance — the token literal appears in legitimate documentation contexts.

### Model Specificity
General. Any agent discussing CI behavior in a commit body could accidentally introduce the token.

## Layering

### Layer Depth
First-order security-countermeasure with structural enforcement. Layered with:
- Prompt-level "Hard rule" in `developer.md` (line 135) and `rebase-resolver.md` (Hard Rule 8) reminding agents about the threat.
- The paren-quoted alternative form recommendation (gives the agent a safe expression).
- The legacy bot-author exemption (defensive measure for auto-rebase replay).

### Related Interceptions
- `ai-sdlc--attention-director--paren-quoted-form-for-ci-skip-tokens` — the prompt-level workaround
- `ai-sdlc--priority-override--pre-push-gate-load-bearing-order` — the chain position
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the gate this protects from being skipped

### Guards Pattern
Guards the workflow-driven governance pattern from token-poisoning. Reinforces the threat-model/external-adversarial position that even accidental tokens can cause governance bypass.

### Based On Assumption
GitHub Actions' substring parsing is unbypassable client-side; the only defense is to refuse pushes that contain the literal tokens.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-88 provenance.
- Hermetic test at `check-skip-ci-marker.test.mjs`.
- The exemption is *narrowly* scoped (specific bot author + specific subject) — surface attack area minimised.
- Error message includes actionable remediation.

### Potential Weaknesses
- Backtick-wrapping vulnerability (`` `[skip ci]` ``) — the parser still matches; the prompt explicitly warns this doesn't defeat.
- Override env var allows bypass.
- The exemption could be abused if an attacker can spoof the bot author.

### Comparable Approaches
GSD has similar marker hygiene but at a different gate. AI-SDLC's distinction is the *exemption-with-explicit-deletion-target* design that anticipates removal once the legacy attestor cycles out.

## Theory Linkage

Anchors **threat-model/external-adversarial** at the token-poisoning layer. Supports **error-theory** at the architectural level: workflow-driven governance must be protected from the workflow-skip surface.
