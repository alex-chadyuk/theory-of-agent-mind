# Interception: Telemetry Field Restriction (No PII / No Paths / No Content)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Accidental exfiltration of sensitive data via telemetry — telemetry payloads grow over time to include argument values, file paths, project names, or proposal content; users discover too late that internal data is leaving their environment
- **Delivery Mechanism**: structural-constraint (code-level allowlist of telemetry fields) + prompt-text (privacy commitments documented in source comments and README)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/telemetry/index.ts` and `src/telemetry/config.ts`
- **Behavior**: telemetry events include only:
  - Command name (e.g., `change.create`, `validate.run`)
  - OpenSpec version
  - Anonymous install ID (random UUID, not derived from machine identifiers)
  - Coarse outcome (success/failure)
- **Quote** (illustrative — exact language reflects code comments and README):
> No arguments, paths, content, or PII is collected. Only command names, version, and an anonymous install ID.

The implementation enforces this by:
- The event-emit functions accept only structured fields from a fixed schema.
- There is no "free-text" or "context" field that would allow accidental inclusion of user data.
- Argument parsing is decoupled from telemetry emission — even if commands accept paths or content, those values never reach the telemetry path.

## The Interception

### Trigger
Activates whenever telemetry is emitted (i.e., on most CLI command invocations when telemetry is not opted out). Trigger is unavoidable for the telemetry data path.

### Redirect
Without the field restriction, the natural growth of telemetry would include:
- Command arguments (often paths, change names, sometimes content snippets).
- File paths (revealing directory structure / project names).
- Stack traces or error messages (revealing internal state).
- Performance details that could leak content size, etc.

The interception redirects telemetry design from "rich diagnostic events" to "minimal usage signals." The redirect is enforced at the code level: there is no schema-level affordance to accidentally include sensitive data.

### Mechanism
*Structural-constraint* (allowlist of fields in code) + *prompt-text* (privacy commitment in documentation):

The structural-constraint layer:
- Telemetry events are typed; the type system disallows fields outside the allowlist.
- Argument values from CLI commands flow through a separate code path that never crosses into the telemetry module.
- Adding a new telemetry field requires a code change — auditable.

The prompt-text layer:
- The privacy commitment is documented in source comments, README, and configuration.
- Users can read what is collected before consenting (or opting out).

This is a *defense-in-depth* mechanism: the structural layer prevents accidental inclusion; the prompt-text layer ensures users understand and trust the boundary.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the restriction, three failure modes activate:

1. **Path leakage**: telemetry includes `--change my-secret-feature` or `path/to/internal-project`, leaking project names and structure.

2. **Content leakage**: telemetry includes proposal/design snippets in error reports, leaking IP.

3. **Trust erosion**: users discover telemetry includes more than expected, lose trust in the framework, and disable it (or refuse to install). The framework loses both data and users.

### How Common Is This Failure
Common in tools that grow telemetry organically. Many frameworks have had public incidents where telemetry was found to include unexpected fields. OpenSpec's strict allowlist suggests the authors prioritized avoiding this category.

### Model Specificity
N/A — this is a substrate concern, not LLM-specific. Affects users of the framework regardless of which LLM they use.

## Layering

### Layer Depth
First-order security countermeasure. It guards user trust in the framework, which is a substrate for all other interactions.

### Related Interceptions
- `open-spec--security-countermeasure--telemetry-ci-auto-disable` — paired countermeasure for CI environments
- `open-spec--behavioral-guardrail--feedback-approval-required` — adjacent privacy-protection mechanism in a different surface (the `feedback` workflow)

### Guards Pattern
Guards the *minimal-surface privacy* pattern. The framework collects minimum data necessary, channels everything else away from the telemetry path.

### Based On Assumption
- Users will not consent to rich telemetry; they will accept minimal usage signals.
- "What is collected" is a contract, not an implementation detail.
- Code-level enforcement prevents organic drift toward richer collection.
- Anonymous install IDs are sufficient for distinct-user counting without deanonymization.

## Effectiveness

### Evidence of Effectiveness
- Allowlist is enforced in code, not just in policy.
- Privacy commitment is publicly documented.
- Multiple opt-out mechanisms (env vars, config) reinforce user control.
- Anonymous install IDs are random UUIDs, not machine-derived.

### Potential Weaknesses
- Anonymous install IDs are still *stable* identifiers — they enable session-stitching across invocations, which is light-touch tracking.
- Coarse outcome flags (success/failure) could correlate with sensitive operations if combined with timing data.
- Users who grant telemetry trust the framework's discipline; there's no cryptographic proof the allowlist is honored.
- The framework's first-party endpoint is itself a trust point (data is sent to OpenSpec's servers).

### Comparable Approaches
- **Claude Code**: telemetry is host-level (Anthropic's policies apply); not framework-controlled.
- **Spec Kit**: no telemetry observed.
- **BMAD**: no telemetry observed.
- **Cursor**: telemetry is host-level.
- **Continue.dev**: explicit telemetry with similar minimal-collection posture.

OpenSpec's first-party telemetry with an explicit minimum-collection allowlist is **distinctive** among analyzed agentic-development frameworks — most either have no telemetry or rely on host-level telemetry rather than framework-level.
