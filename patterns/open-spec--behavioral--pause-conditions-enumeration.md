# Pattern: Pause Conditions Enumeration

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/apply-change.ts`
- **Lines**: 76-82
- **Quote**:
> **Pause if:**
> - Task is unclear → ask for clarification
> - Implementation reveals a design issue → suggest updating artifacts
> - Error or blocker encountered → report and wait for guidance
> - User interrupts

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/apply-change.ts:142-150` (Guardrails) — "Pause on errors, blockers, or unclear requirements - don't guess".
- `OpenSpec/src/core/templates/workflows/continue-change.ts:114` — "If context is unclear, ask the user before creating".
- `OpenSpec/src/core/templates/workflows/propose.ts:79-82` — "If an artifact requires user input (unclear context): Use AskUserQuestion tool to clarify, Then continue with creation".
- `OpenSpec/src/core/templates/workflows/ff-change.ts:70-72` — same as propose.
- `OpenSpec/src/core/templates/workflows/explore.ts:282-289` — explore's posture rules functioning as pause-equivalents ("Don't fake understanding - if something is unclear, dig deeper").
- `OpenSpec/src/core/templates/workflows/sync-specs.ts:137` — "If something is unclear, ask for clarification".
- `OpenSpec/src/core/templates/workflows/onboard.ts:169, 251, 391` — explicit `**PAUSE**` markers at teaching transitions.

## Pattern Description

OpenSpec's apply skill (and analogously, continue/propose/ff/sync) ships a **named set of pause conditions** — a small enumerated list of triggers that, when satisfied, oblige the agent to halt forward progress and surface the issue rather than continue. The canonical four conditions in apply-change.ts are:

1. **Task is unclear** → ask for clarification.
2. **Implementation reveals a design issue** → suggest updating artifacts (proposal/spec/design/tasks).
3. **Error or blocker encountered** → report and wait for guidance.
4. **User interrupts** → halt.

Each condition has a paired action (the "→" half). The list is small (4 items), sharp (each names a distinct trigger), and consistent (same framing across propose/ff/continue/sync with minor wording differences).

The pattern also includes a **calibrated escape hatch** in the loop skills: "If context is critically unclear, ask the user - but prefer making reasonable decisions to keep momentum" (`propose.ts:109`). The threshold for triggering pause is "critically unclear", not "any uncertainty". Routine uncertainty doesn't pause; structural uncertainty does.

## Underlying Theory

OpenSpec's threat model assumes agents have two opposite failure modes around uncertainty:

- **Over-pause** — asking the user about every micro-decision, producing ping-pong sessions that destroy momentum.
- **Plow-through** — implementing past unclear specs, design conflicts, or errors, producing wrong artifacts that compound.

The enumerated-condition list is calibrated to plow-through (the more dangerous mode in OpenSpec's context), but the "prefer momentum" escape hatch protects against over-pause. The four conditions are chosen to capture **structural** issues (the kind the user must resolve) rather than **stylistic** issues (the kind the agent can decide):

- "Task is unclear" — only the user knows what they meant.
- "Implementation reveals a design issue" — the design is the artifact contract; the agent shouldn't unilaterally reinterpret it.
- "Error or blocker" — environmental failures the agent can't recover from alone.
- "User interrupts" — explicit user signal.

The "→ suggest updating artifacts" branch is particularly important: it operationalizes OpenSpec's "actions not phases" stance by making artifact updates the natural recovery path rather than implementation hacking. When apply finds the spec is wrong, the answer is "update the spec, then continue", not "patch around it in code".

The pattern composes with the framework's broader "fluid not rigid" stance: pausing isn't a failure, it's a normal operation that produces a brief return to authoring (continue/propose/sync) before resuming apply. The skills are designed to be re-entrant.

## Mechanism

### Structure
- The pause-conditions list is placed inside the implementation loop step (apply.step6, propose.step4c, ff.step4c, etc.).
- Each condition pairs a trigger (left of "→") with a recovery action (right of "→").
- When triggered, the agent halts the loop, reports state, and either calls AskUserQuestion or waits for user input.
- After resolution, the loop can resume from the same point (state is in tasks.md or filesystem).

### Enforcement
- **Prompt** — explicit list with `→` arrows is prominent in apply/continue/propose/ff/sync.
- **Guardrail** — apply-change.ts:149 "Pause on errors, blockers, or unclear requirements - don't guess".
- **Output template** — apply-change.ts:122-140 includes an "Output On Pause (Issue Encountered)" template with `Issue Encountered`, `Options`, and `What would you like to do?` sections.
- **Calibration** — momentum-bias rule limits over-pausing.

### Variations
- **Apply variant** (canonical) — 4 conditions: unclear task / design issue / error / user interrupt.
- **Continue/propose/ff variant** — primary trigger is "context is unclear" → AskUserQuestion. The other conditions are implicit in the loop body.
- **Sync variant** — generic "If something is unclear, ask for clarification".
- **Verify variant** — verify doesn't pause; it produces a non-blocking report. The pause analog there is the severity tagging (CRITICAL/WARNING/SUGGESTION).
- **Archive variant** — archive doesn't pause for blockers; it warns and confirms. The "warn-not-block" pattern is its escalation analog.
- **Explore variant** — explore's stance contains pause-equivalent dispositions ("Don't fake understanding").
- **Onboard variant** — explicit `**PAUSE**` markers at teaching boundaries (post-explore, post-proposal, post-tasks, post-archive).

## Cross-References

### Relies On Assumptions
- That LLMs can reliably distinguish "structural unclear" (must pause) from "stylistic unclear" (should decide). The "prefer momentum" rule helps but isn't a guarantee.
- That host agents support a clean interrupt model so "User interrupts" is a real trigger.
- That artifact updates are cheap (the suggest-updating-artifacts recovery path).

### Protected By Interceptions
- "Pause on errors, blockers, or unclear requirements - don't guess" — explicit anti-guess directive.
- "If context is critically unclear, ask the user - but prefer making reasonable decisions to keep momentum" — calibrated against over-pause.
- The arrow notation (`→`) makes the condition-to-action coupling visually salient.

### Composes With Patterns
- `open-spec--behavioral--always-ask-selection` — at selection points; pause-conditions handle in-flight ambiguity.
- `open-spec--behavioral--warn-not-block-archive` — different escalation discipline at archive boundary.
- `open-spec--cognitive--calibrated-severity-selection` — verify's analog of the calibration concept.

### Instances Across Frameworks
- **BMAD**: HALT conditions (`bmad--cognitive--halt-condition-escalation`) — much more aggressive enumeration; BMAD halts at many points OpenSpec wouldn't.
- **Spec Kit**: NEEDS CLARIFICATION marker is the analog at spec-authoring time.
- **Claude Code**: "Do not stop unless it's for [AskUserQuestion] or [ExitPlanMode]" — opposite calibration (do NOT pause unless these specific events). OpenSpec is closer to "pause for these specific reasons, otherwise proceed".
- **GSD**: planner's "anti-enterprise pattern detection" includes pause-like discipline for design unknowns.
- The OpenSpec list is distinctive in its compactness and the "→ suggest updating artifacts" recovery branch (route back to authoring rather than mid-implementation hack).

### Theory Linkage
Implements **autonomy-theory** at graduated-autonomy with explicit named exception points. Also implements **quality-theory** at process-correct end — the conditions enumerate process violations that warrant human re-engagement. The "→ update artifacts" recovery shows the framework's commitment to artifact-as-source-of-truth even when implementation is in flight.

## Economic Attributes
- **Cost Tier**: low — pausing is cheap; the cost is the followup turn.
- **When to Skip**: not applicable; pause-conditions are tripped by triggers, not chosen.
- **Tradeoff**: occasional ping-pong with user in exchange for structural correctness when implementations diverge from artifacts.
