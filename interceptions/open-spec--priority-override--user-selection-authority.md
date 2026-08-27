# Interception: User Selection Authority ("Always Let the User Choose")

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: priority-override
- **Target Failure Mode**: Selection-by-agent — when a workflow needs to operate on "a change," the agent picks rather than asking, even when multiple plausible candidates exist
- **Delivery Mechanism**: prompt-text (verbatim repetition + AskUserQuestion tool routing)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 31, 150
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

- **File**: `src/core/templates/workflows/archive-change.ts`
- **Lines**: 26, 141
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 27, 196
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

- **File**: `src/core/templates/workflows/sync-specs.ts`
- **Lines**: 27, 166
- **Quote**:
> **IMPORTANT**: Do NOT guess or auto-select a change. Always let the user choose.

- **File**: `src/core/templates/workflows/bulk-archive-change.ts`
- **Lines**: 34, 281
- **Quote**:
> **IMPORTANT**: Do NOT auto-select. Always let the user choose.

- **File**: `src/core/templates/workflows/archive-change.ts`
- **Lines**: 109, 271
- **Quote** (Guardrails section):
> - Always prompt for change selection if not provided

## The Interception

### Trigger
Activates whenever a skill operates on "a change" but the change name is ambiguous or unspecified. Triggers across all 5 selection-using skills (`continue`, `archive`, `verify`, `sync-specs`, `bulk-archive`). The trigger is the moment the agent could resolve ambiguity by:
- Inferring from conversation context.
- Picking the most-recent-modified change.
- Picking the only-active change.
- Asking the user.

The override establishes that *only the user's choice counts as authoritative* — even when "obvious" answers exist.

### Redirect
Selection authority is redirected from agent inference to user statement. The redirect is operationalized through `AskUserQuestion`:
1. Run `openspec list --json` to enumerate candidates.
2. Use AskUserQuestion to present candidates as options (often with `(Recommended)` markers for hints).
3. Receive the user's response.
4. Proceed only with the user-selected change.

This entry is the *priority-override* form of the related thought interception (`open-spec--thought--auto-select-avoidance`). The thought entry catalogs the prohibition on agent reasoning; this entry catalogs the *authority claim* — the user's choice supersedes any agent inference, even if the agent's inference happens to be correct.

### Mechanism
Verbatim repetition across 5 skills × 2 surfaces (skill body + command body) = 10+ instances of the same canonical sentence. This is the highest-repetition interception in the framework. The repetition itself is the mechanism: a single instance could be evaded; ten instances are the framework's compliance-engineering bet.

The companion architecture: `apply-change.ts` *does* permit auto-select (`Auto-select if only one active change exists`, line 22) — a deliberate carve-out where ambiguity is structurally absent. This carve-out demonstrates the rule is calibrated, not absolute. The user-authority claim applies *when there is a choice to make*, not when the choice is structurally singular.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the user-authority override, the agent's inferences become authoritative by default:
- The user invokes `archive` without specifying a change. Agent picks the most-recent. User intended a different one. Archive moves the wrong directory; user has to git-restore.
- The user says "let's verify the auth work" — agent picks `add-oauth` based on recency, but the user meant `auth-rotation` which they were thinking about earlier. Verify reports issues that are irrelevant to the user's mental model.
- The user invokes `sync-specs` after a commit; agent picks the change associated with their last branch, but the user is mentally on a different change. Wrong main specs get edited.

These failures are *silent* in the sense that the agent reports completion confidently. The user discovers the error only by reviewing the result.

The user-authority rule addresses this by routing all selection through an explicit confirmation channel. The friction (one extra tool call) is the price of correctness.

### How Common Is This Failure
The 10+ verbatim repetitions and the structural carve-out (apply-change permits auto-select when there's no ambiguity) indicate the framework treats this as central. Selection failures are likely the most common observed agent error in OpenSpec usage.

### Model Specificity
Strongest in cooperative-tuned models (Claude, GPT) where "interrupt to ask" friction is dispreferred relative to "make a reasonable inference." The override forces the agent past its trained preference.

## Layering

### Layer Depth
First-order priority-override at the action level. Layered with `open-spec--thought--auto-select-avoidance` (which targets the inference-trajectory) and `open-spec--attention-director--mandatory-status-json-query` (which forces the candidate enumeration that makes selection an explicit decision).

### Related Interceptions
- `open-spec--thought--auto-select-avoidance` — the thought-form companion
- `open-spec--attention-director--mandatory-status-json-query` — the candidate-enumeration mechanism
- `open-spec--behavioral-guardrail--feedback-approval-required` — same authority pattern applied to feedback submission

### Guards Pattern
Guards the human-in-the-loop selection pattern that runs throughout OpenSpec. The pattern depends on the user being the single source of truth for "which change matters now."

### Based On Assumption
- The user's mental model of "current change" cannot be reliably reconstructed from filesystem state
- AskUserQuestion friction (one tool call) is cheap relative to the cost of acting on the wrong change
- The user wants the agent to *enumerate candidates*, not to *pick from candidates*

## Effectiveness

### Evidence of Effectiveness
- 10+ verbatim repetitions — highest-repetition interception in the framework.
- The structural carve-out in `apply-change.ts` (auto-select when only one) demonstrates the rule is calibrated.
- The `(Recommended)` marker in `continue-change.ts:29` allows the agent to *signal* a hint without *acting* on it — a calibrated way to share inference without claiming authority.

### Potential Weaknesses
- An agent could pre-fill AskUserQuestion options in a way that biases the user (e.g., listing the agent's preferred choice first, or with a more enticing description).
- The user can still override into auto-select by saying "just pick the most recent one" — the rule has no anchor against user-authorized agent autonomy.
- The override applies to "change" selection but not to other dimensions (capability selection during sync, scenario selection during verify) — these go through agent judgment.

### Comparable Approaches
- **Claude Code**: `claude-code--priority-override--questions-are-not-consent.md` — adjacent priority claim. OpenSpec's user-authority is upstream of consent (the user must select the target before consent is even meaningful).
- **BMAD**: HALT conditions force user input but at fewer decision points; OpenSpec's user-authority is per-skill rather than per-workflow.
- **Spec Kit**: `spec-kit--priority-override--user-input-primacy.md` — closely analogous. Both frameworks elevate user input as primary; OpenSpec's variant is more granular (selection events) where Spec Kit's is more architectural (input drives spec generation).
