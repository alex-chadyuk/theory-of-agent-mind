# Interception: EnvHookFailure Handler (Budget 1 + Data-Only --no-verify Retry)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: A husky pre-commit (or pre-push) hook fails non-deterministically because the hook runner cannot find its tooling — e.g., `tsc: not found`, `husky/_/...` script missing, `command not found` for a workspace-local binary. The worker's tree is healthy but the hook environment is broken; without a recovery path the worker escalates a transient env issue to operator review.
- **Delivery Mechanism**: declarative handler in `orchestrator-failure-patterns.yaml` + `env-hook-failure.ts` handler with a strict **data-only** allowlist guard
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/orchestrator-failure-patterns.yaml
- **Lines**: 42-45
- **Quote**:
> - mode: EnvHookFailure
>   budget: 1
>   escalateImmediately: false
>   description: 'husky pre-commit fails with tsc/command-not-found. Retry with --no-verify ONLY if change is data-only (backlog/, docs/, spec/, root *.md).'

Supporting (handler implementation):
- **File**: pipeline-cli/src/orchestrator/playbook/handlers/env-hook-failure.ts
- **Lines**: 1-83
- **Quote**:
> Detection: husky pre-commit fails with `tsc not found` / similar env-not-tooling error. The dev's repo has working tools but the hook runner can't find them (PATH issue, missing global, etc.).
>
> Remediation: retry with `--no-verify` ONLY when the change is data-only (paths confined to `backlog/`, `docs/`, `spec/`, root markdown — no source code). Emits `EnvHookSkipped` for audit. Source-code-touching commits are NEVER retried with `--no-verify`; those get escalated.

Path-classification predicates (same file, lines 21-38):
> const SOURCE_PATH_HINTS = [/^pipeline-cli\/src\//, /^ai-sdlc-plugin\//, /\.(ts|tsx|mjs|cjs|js)$/];
> const DATA_ONLY_PATH_HINTS = [/^backlog\//, /^docs\//, /^spec\//, /^\.ai-sdlc\//, /^[^/]+\.md$/];

## The Interception

### Trigger
A push or commit failure whose stderr matches the env-failure regex:
`tsc(:|\s)+not found|command not found|husky.*not found|node:.*Cannot find module|ENOENT.*executable`

i.e., the binary the hook tried to invoke could not be located.

### Redirect
The handler does NOT blindly retry — it gates on the **changed-paths predicate**:
- If ALL changed paths are in `backlog/` | `docs/` | `spec/` | `.ai-sdlc/` | root markdown → retry the push with `--no-verify --force-with-lease` and emit an `EnvHookSkipped` audit event.
- If ANY changed path matches `pipeline-cli/src/`, `ai-sdlc-plugin/`, or any `.ts|.tsx|.mjs|.cjs|.js` extension → return `budget-exhausted` with note `"change touches source code; refusing --no-verify retry per §5.1"`.

The classification is strict-AND: every path must be data-only for the retry to fire.

### Mechanism
Per-mode handler with **budget: 1**. The handler implementation:
1. detects the env-failure stderr signature,
2. classifies the changed paths via two regex lists,
3. on data-only changes, invokes `deps.runner('git', ['push', '--no-verify', '--force-with-lease', ...])`,
4. on source-touching changes, escalates with an explanatory note,
5. emits an `EnvHookSkipped` audit event for the (otherwise opaque) bypass.

The bypass is narrow by construction — `--no-verify` only fires on changes whose paths cannot affect runtime behavior, so the skipped coverage / lint / attestation gates have no real signal to lose. Source-touching changes go through the full hook chain or escalate.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the handler:
- A worker writes a docs-only commit (e.g., a `spec/rfcs/RFC-NNNN.md` update) in an environment where husky's `tsc` lookup fails for an unrelated PATH reason.
- The pre-commit hook exits non-zero.
- The worker has two options, both bad: (a) escalate to operator on what's actually a transient env issue, or (b) `--no-verify` unconditionally (which would also bypass the gate for code changes).

The handler closes this by encoding "the gates have nothing real to check on data-only changes, so `--no-verify` is locally safe — but only there." It refuses the bypass on source code so the gate's enforcement contract holds where it matters.

### How Common Is This Failure
Common enough in this codebase to merit a named mode — the `.husky/_/` shim layout has produced env-resolution failures historically when worker shells inherit a sparse PATH (no global node, no project-local `node_modules/.bin`). The framework treats this as a recurring transient rather than a rare edge case.

### Model Specificity
N/A — detection is pure stderr regex; classification is pure path regex. No model dependency.

## Layering

### Layer Depth
First-order with **a narrowing predicate** (data-only). The handler implements its own admission check (path classification) rather than blindly applying the budget — a meta-pattern of "the retry is allowed but only on the subset where the bypass is safe."

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--orchestrator-budget-per-mode` — parent budget catalogue
- `ai-sdlc--behavioral-guardrail--set-euo-pipefail-pre-push` — the discipline this bypass momentarily breaks (and audits)
- `ai-sdlc--economic--docs-only-pipeline-short-circuit` — the broader pattern of treating docs-only changes as a distinct, lighter pipeline class
- `ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical` — the docs-only auto-approve path it shares conceptual ground with

### Guards Pattern
Guards `ai-sdlc--organizational--pre-push-gate-load-bearing-order` — the pre-push hook chain is the framework's load-bearing gate; without a bounded recovery path for env failures, env flakiness would erode trust in the gate. The data-only carve-out preserves the gate's contract where it matters (source code) while admitting that the gate has no signal to lose on docs-only changes.

### Based On Assumption
- **Data-only changes carry no runtime risk.** Codified in `docs-only-pipeline-short-circuit`: paths under `backlog/`, `docs/`, `spec/`, `.ai-sdlc/`, root `*.md` cannot break build/test/lint.
- **`--no-verify` is acceptable as an audited bypass on the narrow subset where the gate has nothing to gate.** Codified in the `EnvHookSkipped` audit event — the bypass is logged, not silent.
- The host environment is the *substrate* failure, not the code — a recoverable class.

## Effectiveness

### Evidence of Effectiveness
- The `isDataOnlyChange()` predicate has an explicit deny-list (`SOURCE_PATH_HINTS`) checked *before* the allowlist, so accidental matches fail closed.
- The handler logs an audit event (`EnvHookSkipped`) so the bypass leaves a trace — silent-skip is not the contract.
- Budget of 1 prevents loop-on-still-broken-env (escalates after one attempt).

### Potential Weaknesses
- Path-classification is regex-based; a future workflow that touches a non-source path used at runtime (e.g., a YAML schema consumed by a tool) would be misclassified as "data-only."
- The handler doesn't *fix* the env — it bypasses the broken gate. Underlying PATH/tooling issue persists and may re-trigger on the next push.
- The bypass is `--no-verify --force-with-lease` — if a non-husky pre-push enforcement (e.g., GitHub protected-branch hook) is also broken, the retry will still fail.

### Comparable Approaches
Most CI systems treat hook env failure as terminal. AI-SDLC's distinction is the **path-classified recoverable carve-out**: it concedes the operational reality that env failures happen, and engineers a narrow, audited bypass for the subset of changes where the bypass has no real cost.

## Theory Linkage

Supports **error-theory** (architectural side): env failures are classified as substrate-transient rather than agent-failure, and the recovery is structural (path-classified retry) rather than judgment-based. Also supports **quality-theory** (faithful gating in Vision §4): the bypass is loud (`EnvHookSkipped` audit event), not silent — preserving the "gates always speak" contract even when they momentarily skip.
