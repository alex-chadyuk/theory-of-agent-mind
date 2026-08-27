# Assumption: Workflows Are Actions on Artifacts, Not Phases With Gates

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: docs/concepts.md
- **Lines**: 586
- **Quote**:
> **Dependencies are enablers, not gates.** They show what's possible to create, not what you must create next. You can skip design if you don't need it. You can create specs before or after design — both depend only on proposal.

### Supporting Evidence
- **File**: src/core/templates/workflows/apply-change.ts, lines 152-157 — "**Fluid Workflow Integration** This skill supports the 'actions on a change' model: **Can be invoked anytime**: Before all artifacts are done (if tasks exist), after partial implementation, interleaved with other actions / **Allows artifact updates**: If implementation reveals design issues, suggest updating artifacts - not phase-locked, work fluidly".
- **File**: docs/workflows.md, line 277 — "Verify won't block archive, but it surfaces issues you might want to address first." Verify is non-blocking.
- **File**: src/core/templates/workflows/archive-change.ts, lines 36-50 — archive prompts on incomplete artifacts and incomplete tasks but proceeds with confirmation rather than blocking.
- **File**: README.md, line 131 — third bullet: "**Work fluidly** — update any artifact anytime, no rigid phase gates".
- **File**: README.md, line 29 — philosophy line 2: "iterative not waterfall".
- **File**: src/core/artifact-graph/instruction-loader.ts, lines 322-368 — `formatChangeStatus` returns `done | ready | blocked` per artifact, but the only consequence of `blocked` is "this artifact has a missing dep"; there is no global workflow state, no "phase" enum, no gate-clearing mechanism.

## The Assumption

OpenSpec assumes development should be modeled as a *graph of actions over artifacts* (proposal, specs, design, tasks, apply, sync, archive) rather than as a sequence of phases that must complete before the next begins. Dependencies in the artifact graph constrain *order of possibility* (you can't write tasks without specs+design), but they don't constrain *order of work*: you can update specs while implementation is in progress, run apply before specs are 100% done, archive with incomplete tasks (with a warning), and verify at any point. The "actions, not phases" framing is repeated across docs, prompts, and the schema's permissive default.

## Why This Is an Assumption

It is a process-model claim. A framework with the opposite assumption would: (a) freeze artifacts after approval (BMAD does this with frozen tags), (b) require constitution-check style gates between phases (Spec Kit's `analyze` blocking severity), (c) validate every state transition against a state machine. OpenSpec's design is informed by the empirical observation that AI-driven development is iterative — implementing reveals design issues, exploring reveals new requirements — and locking artifacts after a phase boundary creates friction that doesn't reflect reality.

## Implications

(1) **State stays simple.** Without phase enums, the framework only needs to track "does this file exist?" — see `open-spec--agent-capability--filesystem-existence-as-state-machine.md`. (2) **No "approved" state.** OpenSpec has no `proposal.approved.md` or "design frozen" marker. The artifact's content can change at any point until archive. (3) **The user is the only gatekeeper.** Combined with `open-spec--user-interaction--user-as-final-selector.md` and verify being non-blocking, the framework assumes the user has the judgment to know when to call something "done." (4) **Apply can run on incomplete artifacts.** Apply only requires `applyRequires: [tasks]`. If the user wants to start implementation while still iterating on specs, OpenSpec allows it. (5) **Archive can run on incomplete tasks.** With confirmation, the user can archive a change with `- [ ]` tasks remaining — useful for "this is good enough for now" branches. (6) **The structural rigor lives at the artifact-format level**, not the workflow level — Zod schemas enforce markdown grammar; nothing enforces "tasks must be complete before archive."

## Dependencies and Conflicts

### Depends On
- Users have the discipline to update artifacts when implementation deviates ("If implementation reveals design issues, suggest updating artifacts").
- The recommended-tier model can keep artifacts and code in sync without rigid phase boundaries.
- Verify being non-blocking is treated as helpful rather than as a missing safety feature.

### Conflicts With
- Spec Kit's constitution-check gating where CRITICAL findings block progression.
- BMAD's frozen-after-approval tags that prevent artifact mutation.
- Waterfall-style processes where each phase must finish before the next.
- Compliance-driven workflows (regulated industries) where unreviewed changes are unacceptable.

### Related Patterns
- Dependency-graph as enabler-not-gate
- Fluid Workflow Integration ("Can be invoked anytime")
- Warn-not-block on archive (archive-change.ts:36-50)
- Non-blocking verify

### Related Interceptions
- "If implementation reveals a design issue → suggest updating artifacts" (apply-change.ts:79, 304) — pause-and-suggest interception that operationalizes the iterative-not-waterfall stance.
- "Verify won't block archive, but it surfaces issues" (workflows.md:277) — explicit non-blocking framing.

### Theory Linkage
- Strongly supports an Autonomy Theory toward `graduated-autonomy` for the user (the user picks when to lock in) and `constant-oversight` for the agent (agent confirms with user at warning thresholds).
- Connects to a Quality Theory toward `outcome-correct` rather than `process-correct`: the framework cares whether the change matches reality, not whether the workflow followed phases.
- Reinforces a Compliance Theory mostly `structure-based` (markdown grammar enforced) but explicitly `permissive` at the workflow level.
