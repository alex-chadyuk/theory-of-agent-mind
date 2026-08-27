# Interception: Eight-Item "Never Do" List in Generated CLAUDE.md

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Aggregate of common LLM shortcuts during implementation — speed-rationalisation, claiming completion without verification, skipping dependencies, force-pushing, dispatching agents for trivia, ignoring spec
- **Delivery Mechanism**: prompt-text (template-design — host project context-injection)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 591-600
- **Quote**:
> ### Never Do
>
> ❌ Skip tests to "move faster"
> ❌ Implement before writing tests
> ❌ Mark task complete without validation
> ❌ Commit untested code
> ❌ Start dependent tasks before prerequisites
> ❌ Use agents for simple tasks
> ❌ Ignore PRD requirements
> ❌ Force push to main/master

- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 579-589
- **Quote**:
> ### Always Do
>
> ✅ Write tests before implementation (TDD)
> ✅ Use blind-validator before marking complete
> ✅ Check task dependencies before starting
> ✅ Parallelize independent tasks
> ✅ Use agents for complex exploration
> ✅ Run tests frequently
> ✅ Commit only tested code
> ✅ Stay on feature branch until complete
> ✅ Refactor with confidence (tests protect you)

## The Interception

### Trigger
Always-on, evaluated per-action by the host agent. The list functions as a checklist the agent should consult before any potentially risky action (commit, mark-complete, dispatch agent, push, skip step).

### Redirect
Each item maps a forbidden action to its inverse mandate (paired one-to-one with the "Always Do" list immediately above it). The redirect is unambiguous: do the Always Do thing instead of the Never Do thing.

### Mechanism
- **Format**: 8 ❌ items, one per line, no rationale (the rationale is established earlier in the template).
- **Position**: Penultimate section ("Best Practices Summary") — near the end of the document, where the host agent is most likely to scroll back when sanity-checking before an action.
- **Pairing**: Each item has a positive twin in "Always Do", reinforcing the same rule from both directions.
- **Use of emoji**: ❌/✅ as visual anchors — note that the framework's own SKILL.md (the v3.0 codified version) drops emojis everywhere, but the template retains them. The template's audience (a different agent, in a different project, on different sessions) is treated as needing more rhetorical density than the framework's own internals.

## Failure Mode Analysis

### What Goes Wrong Without This
Each line targets an observed failure pattern:
1. **Skip tests** — speed rationalisation (covered separately).
2. **Implement before writing tests** — TDD violation.
3. **Mark task complete without validation** — premature completion (sycophancy + "looks done" heuristic).
4. **Commit untested code** — bypasses CI/test gate.
5. **Start dependent tasks before prerequisites** — cascade failure / state corruption.
6. **Use agents for simple tasks** — over-engineering / cost waste.
7. **Ignore PRD requirements** — drift / scope rationalisation.
8. **Force push to main/master** — destructive operation that loses history.

The list is a compressed catalogue of the framework's threat model for the *implementation* phase; without it, the agent has only general TDD guidance and no specific landmines flagged.

### How Common Is This Failure
Each individual item has been observed widely across LLM coding sessions. The 8-item aggregation suggests a pareto-style selection: these are the *most common* and *most damaging* failures the authors saw.

### Model Specificity
General to all instruction-tuned LLMs. Items 6 and 8 (over-using agents; force-push) are more specific to Claude Code's affordance set — the agent has both capabilities by default and must be reminded not to misuse them.

## Layering

### Layer Depth
First-order on each item, but the *list itself* is a meta-interception against the generic failure of "I forgot the rules". By collecting 8 separate guardrails into one consultable block, it counters the agent's working-memory limit on standing rules.

### Related Interceptions
- Item-by-item: each line maps to a more detailed rule earlier in the template (TDD section, validation section, parallel-task section, commit section).
- `prd-taskmaster--behavioral-guardrail--never-skip-tests-stop-words` — items 1, 2, 4 are reinforcement of the STOP-words interception.
- `prd-taskmaster--attention-director--blind-validator-gate-before-task-complete` (planned) — item 3 explicitly references it.
- Item 8 ("Force push to main/master") is a destructive-operation guardrail; counterpart in the framework is `rollback.sh`'s backup-branch-before-reset (a different anti-destructive pattern).

### Guards Pattern
- `commit-discipline` (items 4, 8)
- `test-first` (items 1, 2)
- `verify-before-claim` (item 3)
- `read-before-write` / dependency-respect (item 5)
- `effort-allocation` (item 6 — economic pattern)
- `artifact-cascade` discipline (item 7 — the PRD as the upstream artifact)

### Based On Assumption
- `prd-taskmaster--llm-behavior--working-memory-on-rules-decays` — implied by the choice to aggregate rules at the document's end where they will be re-encountered
- `prd-taskmaster--threat-model--agent-adversarial-shortcut-seeking` — the list is a catalogue of expected shortcut behaviours
- `prd-taskmaster--development-workflow--tdd-collaboration-model` (TDD + agent-assisted)

## Effectiveness

### Evidence of Effectiveness
- High specificity — each item is a concrete action, not a value or principle.
- Visual format (❌, one per line) supports skim-reading on every session start.
- Paired with positive Always Do — research suggests positive-framed rules are easier to follow than negative ones; pairing both gives the agent a substitute action.
- Eight items is approximately the limit of working memory; the list is sized to be holdable.

### Potential Weaknesses
- The list is in a *generated* file (host CLAUDE.md), so the framework cannot guarantee it remains in place; the user can edit it freely.
- "Use agents for simple tasks" (item 6) is judgment-dependent — what counts as "simple"? An LLM may over-call or under-call; this guardrail provides direction but no decision rule.
- "Ignore PRD requirements" (item 7) is enforced only by the agent's own self-policing — there is no automated PRD-coverage check at task-complete time.
- The "Always Do" + "Never Do" pairing assumes the agent reads both lists; an agent skimming only one half loses context.
- Items 4 ("Commit untested code") and 8 ("Force push to main/master") are not enforced by the toolchain (no pre-commit hook, no protected branch enforcement) — purely advisory.

### Comparable Approaches
- BMAD has a "checkpoint HALT" pattern that converts some Never-Dos into structural blocks (e.g. cannot proceed to next phase without sign-off).
- Spec Kit's Constitution serves a similar role (a single artifact establishing rules) but is more verbose.
- Claude Code's own memory-file conventions include similar do/don't lists; this framework piggy-backs on Claude Code's reading-of-CLAUDE.md mechanism.
- Get-Shit-Done uses a similar pairing pattern but with severity tiers (warn/block).

### Codification Note
This list is one of the *most persuasion-based* surfaces in the framework — it lives in the generated template, not in the codified SKILL.md. The framework moved its own internal interceptions to structural form (script.py, JSON sentinels) but kept persuasion-based interception for its *output* artifact. This bifurcation is consistent with the framework's `wrapper-over-Taskmaster` architecture: structural enforcement for what the framework controls; persuasion for what is delegated to the host agent.
