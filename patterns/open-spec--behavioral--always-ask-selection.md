# Pattern: Always-Ask Selection (Anti-Auto-Pick)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: escalation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/continue-change.ts`
- **Lines**: 19-31
- **Quote**:
> 1. **If no change name provided, prompt for selection**
>
>    Run `openspec list --json` to get available changes sorted by most recently modified. Then use the **AskUserQuestion tool** to let the user select which change to work on.
>
>    Present the top 3-4 most recently modified changes as options, showing:
>    - Change name
>    - Schema (from `schema` field if present, otherwise "spec-driven")
>    - Status (e.g., "0/5 tasks", "complete", "no tasks")
>    - How recently it was modified (from `lastModified` field)
>
>    Mark the most recently modified change as "(Recommended)" since it's likely what the user wants to continue.
>
>    **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/apply-change.ts:19-26` — same anti-auto-pick rule when name not given. (Apply allows auto-select when only one active change exists; otherwise prompt.)
- `OpenSpec/src/core/templates/workflows/verify-change.ts:19-27` — "**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose."
- `OpenSpec/src/core/templates/workflows/archive-change.ts:19-26` — "**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose."
- `OpenSpec/src/core/templates/workflows/sync-specs.ts:21-27` — "**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose."
- `OpenSpec/src/core/templates/workflows/bulk-archive-change.ts:27-34` — multi-select variant: "**IMPORTANT**: Do NOT auto-select. Always let the user choose."
- `OpenSpec/src/core/templates/workflows/explore.ts:130-132` — analogous instinct in explore: "**The user decides** - Offer and move on. Don't pressure. Don't auto-capture."
- `OpenSpec/src/core/templates/workflows/feedback.ts:96-108` — "Always ask: … Only proceed with submission after user confirms."

## Pattern Description

When an OpenSpec skill faces a **selection ambiguity** — choosing among multiple candidate changes, deciding whether to capture an insight as an artifact, deciding whether to submit feedback — the skill must **prompt the user via AskUserQuestion rather than auto-pick**, even when one candidate is "obviously" the right one. The rule is uniform across nearly every skill that performs a selection.

The pattern factors into three operational rules:

1. **Selection requires explicit user choice** — the agent gets candidates from the CLI, presents them with metadata (status, recency, schema), marks the most likely one as "(Recommended)", and waits for the user to pick.
2. **Default-of-one allowed only when truly singular** — apply auto-selects when exactly one active change exists; verify/archive/sync explicitly forbid even that.
3. **Multi-select via AskUserQuestion's multi-select mode** — `bulk-archive` uses the same tool with multi-select to handle batch operations.

The "(Recommended)" marker is a calibrated halfway point: the agent expresses an opinion (recency-based) but still requires user confirmation. Compare with the strict "no recommendation" approach (which would reduce signal) and the "auto-pick recommended" approach (which would violate the rule).

## Underlying Theory

OpenSpec's threat model centers on agents that "fabricate state" or "guess silently". Selection is a high-leverage decision — picking the wrong change to apply, verify, or archive can cause real damage (wrong code edits, wrong specs synced, wrong move-to-archive). Two failure modes are intercepted:

1. **Confident wrong pick** — agent infers the change from chat context ("the user mentioned add-auth earlier") and acts on it; user actually meant a different change. The mandatory ask catches the disambiguation early.
2. **Silent context loss** — across long sessions or after context compaction, the agent's notion of "current change" decays. By forcing a fresh CLI list + user choice, the pattern restores ground truth at every selection point.

The pattern also encodes a **trust model**: the user is the only authority for "which change is current". The agent can recommend but not decide. This is the framework's anti-presumption discipline at the workflow boundary.

The asymmetric apply behavior (auto-select if exactly one) is calibrated: when there's no ambiguity, asking is friction without value; when there are multiple choices, the cost of asking is dwarfed by the cost of picking wrong.

The explore variant ("Offer to capture, user decides") and feedback variant ("Always ask before submitting") apply the same discipline to different decision types — capture, submission — showing the pattern is generalized to any agent action with side effects beyond pure reading.

## Mechanism

### Structure
1. Skill checks if change name provided.
2. If yes: use it.
3. If no: 
   - Run `openspec list --json` (or analogous CLI call).
   - Present top 3-4 candidates via AskUserQuestion.
   - Each candidate annotated with metadata (name, schema, status, recency).
   - Most-recently-modified labeled "(Recommended)".
   - Wait for user response.
4. Use the user-selected change name for subsequent steps.

### Enforcement
- **Prompt** — `**IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.` is repeated verbatim across continue/verify/archive/sync/bulk-archive.
- **Tool requirement** — uses host's `AskUserQuestion` tool (assumed available; required for OpenSpec to work with the host).
- **No bypass** — the rule has no escape clause. Even when context strongly suggests a single change, the skill still asks (except apply's exact-singular case).
- **Multi-select variant** — bulk-archive's "Use AskUserQuestion tool with multi-select" extends the pattern to batch decisions.

### Variations
- **Continue** — top 3-4 by recency, mark "(Recommended)".
- **Apply** — auto-select if exactly one active change; else AskUserQuestion (the framework's only documented "auto-select" branch).
- **Verify** — show changes with implementation tasks; mark "(In Progress)" for incomplete.
- **Archive** — show only active (not archived) changes.
- **Sync** — show changes with delta specs.
- **Bulk-archive** — multi-select with "All changes" option included.
- **Explore (capture)** — user decides whether to capture insights as artifacts.
- **Feedback (submit)** — explicit approval required before submission.
- **Apply (in-progress)** — apply does not require user choice for individual tasks; the user-choice point is the change itself, not the per-task implementation.

## Cross-References

### Relies On Assumptions
- That host agents provide an `AskUserQuestion` tool with multi-option/multi-select capability.
- That users prefer explicit choice over implicit one-shot autonomy for high-stakes decisions.
- That LLMs reliably emit `AskUserQuestion` calls when the prompt requires them (the rule is repeated in every skill to reinforce).

### Protected By Interceptions
- The "**IMPORTANT**: Do NOT guess or auto-select" phrase itself is an attention-director.
- The pattern composes with `open-spec--behavioral--anti-mirror-prompt-leak-discipline` to ensure the asked-question content doesn't bleed into output.

### Composes With Patterns
- `open-spec--cognitive--cli-mediated-ground-truth` — candidates come from CLI, not memory.
- `open-spec--behavioral--warn-not-block-archive` — even when proceeding, the user is asked to confirm.
- `open-spec--cognitive--stance-not-workflow-cognition` — explore's "user decides" is the same anti-presumption.

### Instances Across Frameworks
- **BMAD**: HALT condition escalation (`bmad--cognitive--halt-condition-escalation`) — similar mandatory-pause discipline at decision points; BMAD halts more aggressively for many decisions.
- **Spec Kit**: NEEDS CLARIFICATION cap and clarify command — channel ambiguity through user, not through guess.
- **Claude Code**: AskUserQuestion is the structurally enforced exit-from-plan-mode mechanism. OpenSpec adopts the same tool but uses it for selection rather than approval.
- The OpenSpec variant is distinctive in applying this rule **uniformly** across nearly all selection-bearing skills, with consistent prompt phrasing.

### Theory Linkage
Implements **autonomy-theory** at the constant-oversight end for selection-class decisions — the user is the gatekeeper for "which change". Also implements **error-theory** at psychological end (the agent's tendency to confidently guess is the named failure mode).

## Economic Attributes
- **Cost Tier**: low — one AskUserQuestion call per skill invocation.
- **When to Skip**: when the change name is provided as input (the skill respects user-supplied selection).
- **Tradeoff**: extra user touch in exchange for selection precision. The framework accepts the friction because selection errors are high-cost and the AskUserQuestion tool is fast.
