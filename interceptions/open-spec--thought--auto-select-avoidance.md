# Interception: Auto-Select Avoidance ("Do NOT guess or auto-select a change")

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Selection-by-presumption — agent picks "the obvious change" from a list when more than one active change exists, foreclosing the user's choice
- **Delivery Mechanism**: prompt-text (verbatim repetition across 7 workflow skills)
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

This phrase (or its near-twin `Do NOT auto-select`) appears verbatim in `continue-change.ts`, `archive-change.ts`, `verify-change.ts`, `sync-specs.ts`, `bulk-archive-change.ts`, in both the skill body and the slash-command body — i.e., 10+ surface instances of one canonical interception.

## The Interception

### Trigger
Activates whenever a workflow skill (`continue`, `archive`, `verify`, `sync`, `bulk-archive`) is invoked without an explicit change name and there is more than one active change on disk. The trigger is a *thought-shape*: the moment the agent looks at `openspec list --json` output and starts to reason "this one is most recently modified, so the user must mean this one."

### Redirect
Thinking is redirected from "infer the right change" to "use the AskUserQuestion tool with the top 3-4 candidates as options." The most-recent change can be marked `(Recommended)` (`continue-change.ts:29`) but the *selection event* must originate with the user, not the agent.

### Mechanism
Inline prompt-text repeated near-verbatim across 5 of the 11 workflow skills. The repetition is the mechanism: the framework treats this failure mode as central enough to warrant prompt-level redundancy rather than rely on a single declaration. Each occurrence is paired with a concrete tool invocation pattern (`AskUserQuestion`) so the redirect has a ready-made action surface.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent reads `openspec list --json`, sees 5 active changes, and silently picks one — typically the most recently modified — because that is the cooperative inference an instruction-tuned model produces by default. The user, who may have been mid-thought about a different change, gets work done on the wrong artifact, possibly destructively (archive moves directories; sync edits main specs). The damage is recoverable but requires git restoration; worse, the user's mental model and the agent's diverge silently.

### How Common Is This Failure
Very common for instruction-following LLMs. "Most recently modified" is a strong attractor in any list-of-candidates context, and the cooperative principle pushes the model toward "just pick one and proceed" rather than "interrupt to ask." The framework's choice to repeat this guardrail in 5 separate workflow files (each present in skill + command form) is itself the strongest evidence the OpenSpec authors observed this failure repeatedly.

### Model Specificity
Universal across LLMs but probably stronger in models trained heavily on user-pleasing dialogue (Claude, GPT) where avoiding the friction of "wait, which one did you mean?" is reinforced. The OpenSpec README's recommendation of "Opus 4.5 and GPT 5.2" implies these are precisely the models the guardrail is calibrated against.

## Layering

### Layer Depth
First-order interception — directly catches the act of auto-selection. No second-order layer protecting it; the framework relies on the user noticing the wrong change and correcting.

### Related Interceptions
- `open-spec--priority-override--user-selection-authority` — user is the supreme arbiter of which change is current
- `open-spec--attention-director--mandatory-status-json-query` — the JSON query that *makes* the selection decision visible
- `open-spec--behavioral-guardrail--stop-after-one-artifact` — even if a change is selected, only one step of work proceeds before the next user beat

### Guards Pattern
Guards the human-in-the-loop selection pattern that runs throughout OpenSpec's archive/verify/sync workflows. Without it, the cascade `archive → sync-specs → mv` could fire on a change the user never authorized.

### Based On Assumption
- Users have multiple parallel changes in flight (a brownfield-first framing, see `OpenSpec/openspec/changes/` which currently holds 17 active changes — the dogfood case)
- Most-recent-modification is *not* a reliable proxy for user intent
- AskUserQuestion overhead (one extra tool call) is cheap relative to picking the wrong change

## Effectiveness

### Evidence of Effectiveness
The 10+ verbatim repetitions across skill+command surfaces. The `Mark the most recently modified change as "(Recommended)"` instruction (continue-change.ts:29, 148) is a deliberate compromise: the framework wants the agent to *signal* a hint to the user without *acting* on it. That subtle distinction implies an iteratively refined response to observed behavior — early versions probably let the agent recommend silently, current versions force the recommendation through the user-question channel.

### Potential Weaknesses
- The agent could pre-fill the AskUserQuestion options in a way that biases the user toward the agent's preferred choice (a soft form of evasion).
- Skills like `apply-change.ts` (lines 22-24) explicitly say "Auto-select if only one active change exists" — the guardrail is bypassed when there's only one candidate, which is a legitimate carve-out but means the rule is conditional, not absolute.
- The guardrail does not protect against the agent inventing a change name that doesn't exist; it only protects against picking the wrong one from a real list.

### Comparable Approaches
- **Spec Kit**: `spec-kit--priority-override--user-input-primacy.md` makes user input primary at the spec generation stage but does not have a comparable per-skill selection guardrail (Spec Kit's workflows operate on a single feature branch context).
- **BMAD**: `bmad--behavioral-guardrail--do-not-execute-menu-items-automatically.md` is the closest analog — both frameworks fear agents that helpfully resolve ambiguity by acting.
- **Claude Code**: `claude-code--priority-override--questions-are-not-consent.md` addresses a related but distinct failure (treating user questions as authorization to act); OpenSpec's variant is upstream of consent — the agent must not even *propose* an action on an unselected change.
