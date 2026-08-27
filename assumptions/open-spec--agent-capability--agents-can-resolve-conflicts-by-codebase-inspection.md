# Assumption: Agents Can Resolve Spec Conflicts by Inspecting the Codebase

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/bulk-archive-change.ts
- **Lines**: 63-77
- **Quote**:
> 5. **Resolve conflicts agentically**
>
>    **For each conflict**, investigate the codebase:
>
>    a. **Read the delta specs** from each conflicting change to understand what each claims to add/modify
>
>    b. **Search the codebase** for implementation evidence:
>       - Look for code implementing requirements from each delta spec
>       - Check for related files, functions, or tests
>
>    c. **Determine resolution**:
>       - If only one change is actually implemented -> sync that one's specs
>       - If both implemented -> apply in chronological order (older first, newer overwrites)
>       - If neither implemented -> skip spec sync, warn user

### Supporting Evidence
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 166-197 — two worked examples in the prompt show the expected reasoning chain: "Searching codebase... found src/auth/oauth.ts implementing OAuth flow / Searching codebase... no JWT implementation found / Resolution: Only add-oauth is implemented." The agent is responsible for both the search and the classification.
- **File**: src/core/templates/workflows/bulk-archive-change.ts, lines 236-247 — the guardrail block ratifies the assumption: "Detect spec conflicts early and resolve by checking codebase / When both changes are implemented, apply specs in chronological order / Skip spec sync only when implementation is missing (warn user)".
- **File**: src/core/templates/workflows/verify-change.ts, lines 76-91 — the verify skill makes a structurally identical assumption: "For each requirement from delta specs: Search codebase for implementation evidence ... Assess if implementation matches requirement intent". Code-comprehension scans are also load-bearing for verify.

## The Assumption

OpenSpec assumes the agent can (1) read delta specs, (2) keyword-search a codebase, (3) reliably classify each requirement as "implemented" or "not implemented" based on file/function/test discovery, and (4) sequence the resolution chronologically when both changes are implemented. This is not advisory — it is the only conflict-resolution mechanism for parallel changes touching the same capability. The CLI itself does no conflict detection (the framework report and `openspec-parallel-merge-plan.md` both confirm).

## Why This Is an Assumption

It is a strong claim about agent code-comprehension fidelity in an unbounded keyword-search setting. False negatives (the agent misses an implementation that exists) or false positives (the agent declares something implemented when only stub code is present) directly cause data loss or misordered merges. A framework that disbelieved this capability would: (a) require structured implementation-evidence metadata authored by humans, (b) refuse to bulk-archive when conflicts exist (the `openspec-parallel-merge-plan.md` Phase 0 stop-the-bleeding plan), or (c) provide a deterministic 3-way merge tool. OpenSpec uses the agentic path as the primary mechanism instead.

## Implications

The bulk-archive UX is asymmetric: simple cases (no conflicts, one delta) are nearly mechanical, but conflict cases shift load entirely onto agent reasoning. This makes bulk-archive's quality model bimodal — fine when the agent gets it right, silently destructive when it gets it wrong. It also raises the bar on host-tool capability: the agent must have working code-search tools (`Grep`, `Glob`, `Read`) and enough context to ingest multiple delta specs plus codebase samples simultaneously. Tools that install only OpenSpec skills but lack first-class search (some IDE-only integrations) are at higher risk for incorrect resolutions.

## Dependencies and Conflicts

### Depends On
- The agent has reliable Grep/file-read tools.
- The recommended-tier model (Opus 4.5 / GPT 5.2 per README) can sustain multi-file reasoning across deltas + codebase.
- "Implementation evidence" is keyword-discoverable (i.e., requirement names map to recognizable code identifiers).
- Chronological order from change creation date is a sensible tie-breaker (debatable when neither author saw the other's work).

### Conflicts With
- BMAD's adversarial-review pattern (`bmad--development-workflow--code-review-requires-adversarial-independence.md`) which uses a fresh agent specifically to AVOID the original implementer's blind spots — the bulk-archive resolver IS the implementer (or successor) and may share blind spots.
- Spec Kit's `analyze` severity gating, which forces explicit human conflict resolution rather than agent-mediated.
- OpenSpec's own anti-presumption stance ("Do NOT guess or auto-select a change") is suspended here in favor of "decide which delta wins".

### Related Patterns
- Conflict-detection-then-agentic-resolution (bulk-archive)
- Capability-overlap-map structure (bulk-archive lines 50-58)
- Codebase-as-ground-truth heuristic (verify and bulk-archive both)

### Related Interceptions
- "Skip spec sync only when implementation is missing (warn user)" (bulk-archive-change.ts:241) — a fallback that turns "agent uncertain" into "warn instead of guess".
- The "Apply in chronological order" rule provides a deterministic tie-breaker so the agent doesn't have to creatively choose between two implemented changes.

### Theory Linkage
- Supports an Autonomy Theory positioned toward `graduated-autonomy`: the framework lets the agent decide alone in many cases, but escalates to "warn user" when neither change is implemented.
- Reinforces an Externalization Theory toward `prosthetic-cognition` (the codebase is the durable artifact the agent re-reads to derive truth) while maintaining a Quality Theory toward `outcome-correct` ("did the merged spec reflect what's actually shipped?").
