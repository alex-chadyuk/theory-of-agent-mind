# Interception: Telemetry CI Auto-Disable + Multi-Channel Opt-Out

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Telemetry collection in environments where (a) the user is unaware (CI/CD), (b) consent cannot be meaningfully given (automated systems), or (c) the user has opted out via environment-standard signals (DO_NOT_TRACK) that the framework should respect
- **Delivery Mechanism**: structural-constraint (environment detection in `src/telemetry/config.ts`) + ecosystem-standard support
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/telemetry/config.ts`
- **Behavior**: telemetry is auto-disabled when:
  - `OPENSPEC_TELEMETRY=0` is set (project-specific opt-out)
  - `DO_NOT_TRACK=1` is set (industry-standard opt-out)
  - `CI=true` is set (running in CI environment)
  - Other CI environment markers detected (`GITHUB_ACTIONS`, etc.)
  - Telemetry has been disabled in the user's profile

These checks happen *before* any telemetry event would be queued, ensuring no opt-out condition results in zero data collection (rather than collected-then-discarded).

## The Interception

### Trigger
Activates on every telemetry-emit code path. Trigger is environment-state evaluation.

### Redirect
Without auto-disable, telemetry from CI environments would dominate the dataset:
- CI runs the framework many times per developer session.
- CI environments cannot consent meaningfully (no human present).
- CI runs may execute against many projects (cross-contaminating signals).
- CI users (devops engineers) often differ from human users (developers) — confounding usage analysis.

The interception redirects from "collect everywhere" to "collect only in interactive human contexts where consent is meaningful." 

The multi-channel opt-out (project env var + industry standard + CI detection) provides three orthogonal axes for users to signal "don't collect": project-specific (`OPENSPEC_TELEMETRY=0`), ecosystem-wide (`DO_NOT_TRACK=1`), and contextual (CI detection).

### Mechanism
*Structural-constraint*: environment evaluation gates the entire telemetry path.

The mechanism's distinctive features:
1. **Three orthogonal opt-out channels**: even if a user forgets one, others may catch the case.
2. **Ecosystem-standard support**: `DO_NOT_TRACK` is honored, demonstrating the framework respects industry conventions rather than only its own.
3. **Default-off in non-interactive environments**: the framework presumes "no telemetry" rather than "yes telemetry" when context is ambiguous.
4. **Pre-emit gating**: telemetry is suppressed *before* generation, not *after* (no risk of data leak via bug in suppression).

This is an implementation of *fail-safe defaults*: when in doubt, don't collect.

## Failure Mode Analysis

### What Goes Wrong Without This
Without this interception:

1. **CI flooding**: a single repository running OpenSpec validation in every PR check generates 100x the telemetry volume of human developers, biasing usage data and potentially exhausting the framework's telemetry budget.

2. **Industry-standard non-compliance**: users who set `DO_NOT_TRACK=1` expecting universal honoring are disappointed, eroding trust.

3. **Project-specific no-opt-out**: if only a global setting existed, users wanting telemetry off in one project but on elsewhere couldn't comply.

4. **Audit non-compliance**: corporate environments often have policies forbidding telemetry; without env-var opt-out, the framework cannot be deployed in those environments.

### How Common Is This Failure
Universal in tools that emit telemetry. Tools without CI auto-disable routinely show CI-dominated telemetry; tools without `DO_NOT_TRACK` support routinely face user complaints.

### Model Specificity
N/A — substrate concern.

## Layering

### Layer Depth
First-order security countermeasure. Composes with the telemetry-field-restriction interception for defense-in-depth.

### Related Interceptions
- `open-spec--security-countermeasure--telemetry-field-restriction` — paired field-level countermeasure
- `open-spec--security-countermeasure--detection-then-confirm-migration` — same philosophy of fail-safe defaults applied to file-deletion

### Guards Pattern
Guards the *meaningful-consent* pattern: data is only collected when consent can be meaningfully given (interactive human session, not opted out).

### Based On Assumption
- CI sessions cannot consent
- Users have heterogeneous opt-out preferences (per-project, per-machine, per-environment)
- Industry-standard signals should be honored
- Fail-safe-default for telemetry is "off" not "on" when context is ambiguous

## Effectiveness

### Evidence of Effectiveness
- Multiple orthogonal opt-out channels.
- Ecosystem-standard `DO_NOT_TRACK` support (not just framework-specific).
- Pre-emit gating (no leak via post-emit suppression bugs).
- CI auto-detection covers cases where the user forgets to opt out.

### Potential Weaknesses
- CI detection is heuristic (checking common env vars); a non-standard CI environment might not be detected.
- The opt-out is "off" but the framework still loads the telemetry module; a vulnerability there could matter even when opted out.
- No telemetry-receipt UX: users who opt-in have no easy way to see what was sent and verify the field-restriction promise.

### Comparable Approaches
- **Spec Kit**: no telemetry to disable.
- **BMAD**: no telemetry to disable.
- **Claude Code**: telemetry is host-level; opt-out is at the host.
- **Cursor**: telemetry is host-level; opt-out is at the host.
- **GSD**: not observed.

OpenSpec is **distinctive** in providing framework-level telemetry with framework-level opt-out (not relying on the host). The CI auto-disable + `DO_NOT_TRACK` support indicates considered design.
