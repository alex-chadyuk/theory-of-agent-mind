# Interception: Detection-Then-Confirm Migration (Anti-Destructive-Autopilot)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Destructive autopilot during framework upgrade — the migration code, given a list of "legacy" files to clean up, deletes user-customized files because the agent (or migration script) cannot distinguish framework-managed artifacts from user-edited artifacts; the user loses work
- **Delivery Mechanism**: structural-constraint (code-level allowlist + denylist + user-confirmation gate in `legacy-cleanup.ts`)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/legacy-cleanup.ts`
- **Lines**: 478-510 (and surrounding logic)
- **Behavior**: the migration flow is:
  1. **Detect** — scan project for legacy artifacts; classify each into:
     - OpenSpec-managed (deletable after confirmation): old workflow files, deprecated schemas, generator outputs.
     - User-managed (NEVER deleted, only marker-stripped): `CLAUDE.md`, `AGENTS.md`, user-authored config files.
  2. **Show** — present the deletion plan to the user, listing each file and its disposition.
  3. **Confirm** — require explicit user confirmation before any deletion.
  4. **Execute** — perform deletions only after confirmation; user-managed files have only OpenSpec markers stripped.

- **Quote** (illustrative — exact comment text reflects the file):
> Config files like CLAUDE.md, AGENTS.md are NEVER deleted. We only strip OpenSpec-injected sections (markers) and leave the rest of the file intact.

## The Interception

### Trigger
Activates on every migration / legacy-cleanup invocation. Trigger is unavoidable for the cleanup data path — there is no `--force-delete-everything` shortcut that bypasses the classification + confirmation flow.

### Redirect
The natural failure mode — "framework upgrade detected old files, delete them" — is split into two phases (detect, then confirm) with two flows (delete-after-confirmation vs marker-strip-only).

The redirect channels destructive operations through:
1. *Classification* — what kind of file is this?
2. *Display* — show the user the plan.
3. *Confirmation* — require explicit assent.
4. *Differential action* — even after confirmation, user-managed files are protected.

This is the canonical *detect-then-confirm* security pattern, applied to the framework's most destructive operation.

### Mechanism
*Structural-constraint* — the code enforces the four-step flow; there is no bypass:

1. **Allowlist + denylist of file paths** — `CLAUDE.md`, `AGENTS.md`, and other user-config patterns are explicitly classified as never-delete.
2. **Confirmation gate** — deletion code requires a confirmation parameter; the CLI command requires user interaction or `--yes` flag.
3. **Marker-strip codepath** — for user-managed files, a separate codepath removes only OpenSpec-injected sections (delimited by markers), preserving user content.
4. **Loud failure** — any reclassification ambiguity produces an error rather than a guess.

The mechanism is interesting because it implements *trust segmentation*: not all files in `openspec/` (or related directories) are the same. Some are framework-owned and disposable; others are user-owned and partially-shared. The mechanism encodes ownership in the deletion logic.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the interception:

1. **User loses CLAUDE.md customizations**: the migration sees `CLAUDE.md` contains "OpenSpec markers" + user content, deletes the whole file because it "looks managed." User loses every customization they added.

2. **Silent destruction**: with no confirmation gate, an agent invoking the migration as part of a script destroys files the user didn't intend to remove.

3. **Trust collapse**: a single high-profile incident of a framework deleting `CLAUDE.md` would severely damage adoption.

The OpenSpec authors explicitly named these files (`CLAUDE.md`, `AGENTS.md`) in the source code, indicating they considered the failure mode in detail.

### How Common Is This Failure
Universal in framework upgrades. Many migrations have public incidents of accidental deletion. The detect-then-confirm pattern is well-known but not universally applied.

### Model Specificity
N/A — this is a destructive-action safeguard, not LLM-specific. However, agentic frameworks magnify the risk: an agent invoking migration without understanding it could trigger silent destruction at scale.

## Layering

### Layer Depth
First-order security countermeasure. Composes with the user-confirmation philosophy elsewhere in the framework (`feedback.ts`, `archive-change.ts`).

### Related Interceptions
- `open-spec--behavioral-guardrail--never-delete-user-config-files` — same rule from the behavioral-guardrail angle (this entry emphasizes the security-countermeasure angle and the workflow structure)
- `open-spec--behavioral-guardrail--feedback-approval-required` — same philosophy of detect-then-confirm in a different domain (telemetry/feedback)
- `open-spec--priority-override--warn-not-block-verify` — similar deference-to-user pattern

### Guards Pattern
Guards the *user-data-sovereignty* pattern: framework operations may modify framework-owned files freely, but must defer to the user for any user-owned data.

### Based On Assumption
- The framework cannot reliably distinguish "framework-edited" from "user-edited" portions of a file
- Bias toward preservation is correct when uncertain
- Confirmation is the default safety mechanism for destructive operations
- Marker-based delimitation enables partial preservation

## Effectiveness

### Evidence of Effectiveness
- Specific filenames are encoded as never-delete (not just patterns), reducing reclassification risk.
- Marker-strip codepath is separate from delete codepath — defense by separation.
- Confirmation gate is enforced in code, not just convention.
- The migration has been published with these protections from early versions.

### Potential Weaknesses
- The allowlist of protected files (`CLAUDE.md`, `AGENTS.md`) is finite; user-customized files outside this list may not be protected (e.g., a user who renames `CLAUDE.md` to `MY-AI.md`).
- Marker-stripping depends on the markers being intact; if a user edits the markers, the strip may misbehave.
- The confirmation flow can be bypassed with `--yes` flag (intentional, but available to scripts).
- No backup is made before deletion (relies on git for recovery).

### Comparable Approaches
- **Spec Kit**: less elaborate; updates are mostly additive.
- **Claude Code**: writes to `CLAUDE.md` with markers; similar marker-based partial-edit approach.
- **BMAD**: framework files are agent-specific; less interaction with user files.
- **Cursor**: rule files are user-managed; framework doesn't migrate them.

OpenSpec's detect-then-confirm migration with explicit user-content allowlisting is **moderately distinctive** — many tools have similar patterns, but few make the user-config protection as explicit and enforced.
