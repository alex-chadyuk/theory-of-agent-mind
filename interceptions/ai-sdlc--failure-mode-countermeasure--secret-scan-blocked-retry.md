# Interception: SecretScanBlocked — Reformat Literal Secrets to Template Construction

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Push rejection by GitHub Secret Scanning — agent's code contains a literal secret pattern (API key shape, token format) that triggers GitHub's repository rule violations; push declined with "Secret Scanning" mention
- **Delivery Mechanism**: orchestrator-failure-patterns.yaml `SecretScanBlocked` mode with budget=2 + reformat literal patterns to template-literal construction
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 22-25
- **Quote**:
> - mode: SecretScanBlocked
>   budget: 2
>   escalateImmediately: false
>   description: 'git push rejected with `push declined due to repository rule violations` + `Secret Scanning` mention. Reformat literal-secret patterns to template-literal construction; recommit; retry push.'

## The Interception

### Trigger
A `git push` fails with stderr containing both `push declined due to repository rule violations` and `Secret Scanning`. The handler's `detect()` matches both substrings.

### Redirect
Reformat the offending literal:
- Convert hard-coded `apiKey = "sk-..."` to template-literal construction: `apiKey = \`sk-\${restOfKey}\`` or similar split.
- The reformat makes the string not match GitHub's secret-shape patterns while preserving the semantic value.

Recommit, retry push. Up to 2 attempts.

### Mechanism
Per-handler implementation. Note: the reformat itself is non-trivial — the framework documents the *strategy* but the exact implementation depends on which secret pattern was detected. The handler may use the developer subagent to perform the reformat (cross-budget cost).

## Failure Mode Analysis

### What Goes Wrong Without This
Without the handler, the push fails and the orchestrator escalates immediately. Operator must:
- Look at the failed push.
- Identify which secret triggered.
- Decide whether it's a real secret (operator-relevant) or a test fixture (reformat-able).
- Reformat or escalate.

The handler automates the reformat-able case (budget=2) and escalates the real-secret case (budget exhausted).

### How Common Is This Failure
Common when adding test fixtures or example configurations. Frequency depends on the codebase's relationship to secrets.

### Model Specificity
N/A — orchestrator-level.

## Layering

### Layer Depth
First-order failure-mode handler. Layered with the broader orchestrator-budget-per-mode pattern.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent
- `ai-sdlc--security-countermeasure--ci-skip-marker-gate` — sibling marker-class defense

### Guards Pattern
Guards the autonomous-loop from being blocked by secret-shape false-positives in test fixtures.

### Based On Assumption
Most secret-scan triggers are false-positives (test fixtures, example configs); a bounded reformat retry resolves most cases.

## Effectiveness

### Evidence of Effectiveness
- Budget=2 reflects "two reformats should cover the common case."
- Per-handler implementation testable.

### Potential Weaknesses
- The reformat strategy is generic; specific secret shapes may need specific handling.
- Reformatting a real secret (not a fixture) would obscure the real issue.
- The handler can be invoked by the developer subagent which costs additional budget.

### Comparable Approaches
Unique to AI-SDLC. Most frameworks treat secret-scan failures as terminal.

## Theory Linkage

Supports **error-theory** at the architectural level: even adversarial-class failures (secret-scan triggers) have structural handlers if the failure shape is enumerable.
