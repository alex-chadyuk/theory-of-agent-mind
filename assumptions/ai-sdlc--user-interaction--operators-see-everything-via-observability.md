# Assumption: Operator Trust Requires Full Pipeline Observability

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/VISION.md`
- **Lines**: 86-88
- **Quote**:
> - **You see everything.** (Pipeline observability is non-negotiable — black-box execution destroys the trust the Decision Engine requires.)

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 139-145 — every workflow stage emits a structured progress line:
> For each major stage, emit a single progress line so the operator can follow along:
>
> ```bash
> echo "[ai-sdlc-progress] <stage>: <one-line status>"
> ```

- **File**: framework report — Quality Assurance Model #10
> OpenTelemetry exporter (`orchestrator/src/otel-exporter.ts`), structured logger, audit archival (`audit-archival.ts`), audit SQLite sink, audit export.

- **File**: RFC-0023 — Operator TUI (RFC-0023-operator-tui-pipeline-monitoring.md) — the dedicated operator surface.

## The Assumption

The framework holds that operator trust in the Decision Engine *requires* full pipeline observability — "black-box execution destroys the trust the Decision Engine requires." This is treated as load-bearing on adopter acceptance. Every stage of the pipeline (plan → implement → verify → commit → rebase → push → PR) emits a structured progress line; every orchestrator event is logged to `events.jsonl`; OpenTelemetry exports structured traces; the Operator TUI is a dedicated surface for live monitoring.

## Why This Is an Assumption

The alternative is the "trust the framework, look at the outputs" pattern — where the operator sees only the final commit / PR / merge and trusts the pipeline produced it correctly. AI-SDLC explicitly rejects this. The framework's reasoning is articulated in Vision §6: trust depends on *every* step being observable. The structured `[ai-sdlc-progress]` lines emitted by the developer subagent are not just for human readability — they are the in-context observability layer. The TUI, OpenTelemetry exporter, audit SQLite sink, and `events.jsonl` are independent observability substrates because the framework expects different operators to observe differently (terminal-watcher, dashboard-watcher, audit-log-reviewer).

## Implications

- The developer subagent's prompt mandates `[ai-sdlc-progress]` lines at every stage — three for the implementation arc (plan, implement, verify, commit), three for the Definition of Done (rebase, push, pr).
- `events.jsonl` is the orchestrator's structured event log.
- A dedicated Operator TUI (RFC-0023) ships as part of the framework.
- The orchestrator exports OpenTelemetry traces, structured logs, and audit archival.
- The MCP `list_detected_patterns` tool surfaces telemetry-derived patterns to the operator without requiring the operator to read JSONL.
- The framework's "audit-only" attestation posture (AISDLC-140 sub-4 removed the CI-side auto-attestor; attestation is now signed locally and verified server-side) keeps the operator in the loop on every attestation event.

## Dependencies and Conflicts

### Depends On
- Operators having the bandwidth to actually consume the observability streams.
- The progress lines being faithfully emitted by the subagent.
- The TUI / dashboard surfaces being trustworthy mirrors of the orchestrator state.

### Conflicts With
- Frameworks that prefer "just send me the diff" minimalism for operator UX.

### Related Patterns
- Structured-progress-line pattern (`[ai-sdlc-progress] <stage>: <status>`).
- Multi-surface observability pattern (TUI + OTel + JSONL + audit SQLite).
- Adopter-promise-as-architecture-constraint pattern (Vision §6 codifies the architectural commitment).

### Related Interceptions
- The structured-progress-line requirement is an attention-director on the agent.
- The TUI exists to direct operator attention to the right pipeline state.

### Theory Linkage
Linked to the **autonomy theory**: AI-SDLC's graduated autonomy is *conditioned on* observability — the framework can take more autonomy precisely because nothing is hidden. Linked to the **compliance theory**: the framework persuades operators to trust autonomous loops by ensuring every step is auditable.
