# Interception: Cross-Harness Independence — Reviewer Can't Run on Implementer's Harness

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Agent-disagreement-collapse via shared harness — a reviewer agent running on the same harness as the implementer shares biases, training distributions, and prompt-injection vulnerabilities; reviewer approvals provide no independent signal
- **Delivery Mechanism**: `requiresIndependentHarnessFrom: implement` declaration on reviewer agents + `enforceIndependence` filter in `orchestrator/src/harness/independence.ts` + server-side enforcement in `verify-attestation.yml`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/code-reviewer-codex.md (lines 13-15)
- **Quote**:
> harness: codex
> requiresIndependentHarnessFrom:
>   - implement

- **File**: orchestrator/src/harness/independence.ts
- **Lines**: 27-49
- **Quote**:
> /**
>  * Filter a stage's candidate harness chain to preserve independence from named upstreams.
>  */
> export function enforceIndependence(
>   candidateChain: HarnessName[],
>   requiresIndependentFrom: string[],
>   upstreamRuns: UpstreamRun[],
> ): IndependenceResult {
>   const upstreamMap = new Map(upstreamRuns.map((r) => [r.stage, r.resolvedHarness]));
>   const forbidden = new Set<HarnessName>();
>   for (const stage of requiresIndependentFrom) {
>     const h = upstreamMap.get(stage);
>     if (h) forbidden.add(h);
>   }
>   const effectiveChain = candidateChain.filter((h) => !forbidden.has(h));
>   ...
> }

## The Interception

### Trigger
The orchestrator selects a harness for a reviewer stage. The reviewer's `requiresIndependentHarnessFrom` list names upstream stages (typically `implement`). The filter checks which harness ACTUALLY ran the upstream stage (which may differ from declared if a fallback was used) and removes it from the candidate chain.

### Redirect
The candidate harness chain is filtered to exclude any harness that ran a named upstream stage. If the chain becomes empty, `violated: true` is set and the caller must apply `onFailure` policy.

### Mechanism
Pure-function filter:
1. Build a map from upstream-stage to actually-resolved harness.
2. Compute the forbidden set from the `requiresIndependentFrom` list.
3. Filter the candidate chain.

Also: `validateIndependenceGraph` ensures the `requiresIndependentHarnessFrom` references form a DAG (no cycles, all references point to strictly-upstream stages).

Server-side: `verify-attestation.yml` enforces the same rule by checking the attestation envelope's `harness` field — if the implementer's harness is named, the code+test reviewers must NOT share it.

## Failure Mode Analysis

### What Goes Wrong Without This
Developer subagent runs on `claude-code`. Code reviewer runs on `claude-code` (same model family). Reviewer "approves" because both agents share the same prompt-injection vulnerabilities and the same blind spots. Approval signal is zero — operator gets a green check that doesn't represent independent review.

The framework's threat model: agent failures cluster by harness. Cross-harness review provides genuine independence.

### How Common Is This Failure
The framework treats this as the load-bearing safety property for cross-harness review (RFC-0010 §13.10 Q8). Investment level (dedicated TypeScript module + server-side enforcement) reflects high importance.

### Model Specificity
The mechanism is harness-agnostic; the failure mode is general across model families.

## Layering

### Layer Depth
First-order architectural countermeasure with declarative source + structural enforcement + server-side verification. Three-layer defense:
1. **Declarative**: agent frontmatter `requiresIndependentHarnessFrom`.
2. **Client-side**: `enforceIndependence` filter at dispatch time.
3. **Server-side**: `verify-attestation.yml` rejects PRs whose envelope shows shared-harness reviewers.

### Related Interceptions
- `ai-sdlc--security-countermeasure--codex-bridge-readonly-sandbox` — Codex-specific defense
- `ai-sdlc--attention-director--review-input-data-fence` — prompt-injection defense
- `ai-sdlc--failure-mode-countermeasure--reviewer-major-critical-respawn` — reviewer escalation

### Guards Pattern
Guards the multi-perspective review pattern's *meaningfulness*. Without independence, multi-reviewer fan-out is theatre.

### Based On Assumption
Agent failures cluster by harness. Cross-harness review provides genuine independent signal. The framework refuses to allow same-harness review to satisfy the independence contract.

## Effectiveness

### Evidence of Effectiveness
- Pure-function implementation (fully testable).
- Hermetic tests on the filter + the DAG validator.
- Server-side enforcement provides defense-in-depth — even if the client misconfigures, the verifier rejects.
- `CyclicIndependenceConstraintError` makes misconfiguration visible at startup.

### Potential Weaknesses
- Independence is per-harness, not per-model — two `claude-code` runs on different model versions are still considered "same harness."
- If only one harness is available (e.g., Codex CLI not installed), the filter empties the chain and the run fails.
- The `requiresIndependentHarnessFrom` field is declarative — depends on agent files being correctly tagged.

### Comparable Approaches
Unique. No other analyzed framework has a dedicated cross-harness-independence enforcement layer.

## Theory Linkage

Anchors **error-theory** in the architectural direction at the *meta* level: agent failure modes cluster by harness, and the defense is harness-diversity. Supports **quality-theory** at the outcome-correct level: review signal is meaningful only if independent.
