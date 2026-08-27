# Interception: Review-Policy Trust-Boundary Table (Trusted vs Untrusted Sources)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Indiscriminate injection flagging — reviewer agent flags every string concatenation and every `JSON.parse` call as a security issue, ignoring that some inputs come from trusted sources (config files, platform env vars) and pose no risk
- **Delivery Mechanism**: explicit tabulated trusted/untrusted source list in `review-policy.md` and `security-reviewer.md`
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-policy.md
- **Lines**: 42-54
- **Quote**:
> ## Threat Model
> ### Trusted Input Sources (do NOT flag for injection)
> - `.ai-sdlc/*.yaml` pipeline configuration files — committed by maintainers
> - `orchestrator/src/defaults.ts` constants — hardcoded values
> - Environment variables set by the platform (`CLAUDE_PROJECT_DIR`)
> - `resolveRepoRoot()` output — git working directory
>
> ### Untrusted Input Sources (DO flag for injection)
> - Issue titles and bodies from GitHub (user-submitted)
> - PR bodies and review comments
> - CLI arguments from external callers
> - Agent output (filesChanged, summary) — LLM-generated

Reinforced at:
- **File**: ai-sdlc-plugin/agents/security-reviewer.md (lines 31-42)
- **Quote**: Same trusted/untrusted lists with security-reviewer specific framing.

## The Interception

### Trigger
A reviewer agent encounters a code path that consumes input. The trigger is the agent's about-to-flag judgment.

### Redirect
Consult the table: is the input source trusted (suppress finding) or untrusted (continue evaluation)? If trusted, the finding is suppressed regardless of how the input is consumed.

### Mechanism
Explicit tabular content in review-policy.md and security-reviewer.md. Loaded via the SessionStart conditional pointer + MCP `get_review_policy` tool. The lists are concrete (specific file paths, specific function names) so the agent can pattern-match without judgment.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer flags `JSON.parse(readFileSync('.ai-sdlc/agent-role.yaml'))` as a security issue (deserialisation of untrusted data). The fix would be to refuse to read agent-role.yaml — which would break the framework. Operator wastes time arguing against the finding.

### How Common Is This Failure
Common LLM bias: any read-and-parse looks like an injection vector unless the source is named as trusted. The framework's investment in the explicit table reflects this.

### Model Specificity
General LLM tendency to over-flag injection. Security-tuned reviewer agents particularly prone.

## Layering

### Layer Depth
First-order attention-director. Layered with:
- Principle 3 (Trust Boundaries) in `review-principles.md`
- The `review-exemplars.yaml` corpus (20 labeled examples)
- The Golden Rule ("When in doubt, approve with a suggestion")

### Related Interceptions
- `ai-sdlc--thought--theoretically-possible-not-critical` — severity-honesty partner
- `ai-sdlc--thought--evidence-first-no-trace-no-flag` — trace-required partner
- `ai-sdlc--thought--context-awareness-before-flag` — surrounding-code partner

### Guards Pattern
Guards the multi-perspective review pattern from noise generation. Reinforces the framework's calibration of "real attack surface" vs "looks-like-attack-surface."

### Based On Assumption
Reviewer agents need explicit source classification; pattern-matching alone produces too many false positives. The trusted-list approach is more reliable than asking the agent to "judge for itself."

## Effectiveness

### Evidence of Effectiveness
- Tabulated explicit lists (vs. heuristic guidance).
- Same lists appear in two files (review-policy + security-reviewer) — duplication-for-reliability.
- Calibrated by `review-exemplars.yaml` (20 cases).

### Potential Weaknesses
- The lists are static; new trusted/untrusted sources require explicit additions.
- The agent must remember to consult the table; no automated check that the table was actually used.
- A new source not in either list defaults to flagging (right call for security, but produces false-positives for legitimately trusted sources).

### Comparable Approaches
Spec Kit lacks a similar threat-model table. Superpowers and GSD have similar conventions implicitly. AI-SDLC's distinction is the *explicit tabulated form* alongside the principle.

## Theory Linkage

Supports **quality-theory** at the calibrated-precision level: a finding is correct only if the source is plausibly untrusted. Supports **error-theory**: reviewer false-positives are framed as a structural failure mitigable by explicit source classification.
