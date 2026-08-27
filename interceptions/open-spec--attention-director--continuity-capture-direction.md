# Interception: Continuity Capture Direction (Findings → Artifacts, Not Chat)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: attention-director
- **Target Failure Mode**: Cross-session knowledge loss — when work spans multiple agent sessions, valuable findings (POC analysis, design decisions, scoping conclusions) live only in chat history, are lost when the chat is cleared, and have to be re-derived in future sessions
- **Delivery Mechanism**: prompt-text (explicit direction in the workspace reimplementation entry-point document)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `WORKSPACE_REIMPLEMENTATION_START_HERE.md`
- **Lines**: 67
- **Quote**:
> Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history.

- **File**: `WORKSPACE_REIMPLEMENTATION_START_HERE.md`
- **Lines**: 49-65
- **Quote**:
> ## Before Editing
>
> For the slice you are about to implement, inspect the pinned POC commit using `POC_REFERENCE_GUIDE.md`, then write down:
>
> ```text
> POC findings for <slice>:
>
> User behavior to preserve:
> - ...
>
> Tests or examples worth translating:
> - ...
>
> Implementation shortcuts to avoid:
> - ...
>
> Open design questions:
> - ...
> ```
>
> Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history.

- **Cross-reference**: `README.md` framing
> "AI coding assistants are powerful but unpredictable when requirements live only in chat history"

## The Interception

### Trigger
Activates whenever the agent (often working on the workspace reimplementation, but generalizable) produces *durable findings* — analysis results, design decisions, scoping conclusions, identified risks. The trigger is the moment the agent forms a thought worth preserving across session boundaries.

### Redirect
Findings are redirected from "I'll keep this in mind for the rest of this session" to "I'll write this into an OpenSpec artifact (proposal/spec/design/tasks) so a future session can re-load it." The redirect routes attention from *transient working memory* to *durable artifact storage*.

The provided four-bucket scaffold (User behavior to preserve / Tests or examples worth translating / Implementation shortcuts to avoid / Open design questions) gives the agent a concrete capture template.

### Mechanism
*Prompt-text* delivered through a "fresh-agent entry point" document. The mechanism's distinctive feature: the document is explicitly designed to be the *first thing* a new agent reads when continuing the workspace reimplementation work. The framing `Start Here` and the explicit reading order (lines 19-24) establish this as the canonical onboarding sequence for cross-session work.

The attention-director operates at three levels:
1. *Document-level*: `WORKSPACE_REIMPLEMENTATION_START_HERE.md` itself as a session-start orientation surface — the agent is directed to it via `grep` (line 5: "This is the grep-friendly entry point").
2. *Procedural-level*: the "Before Editing" four-bucket scaffold — explicit capture template.
3. *Imperative-level*: the bare directive `Capture durable findings ... so future sessions do not depend on chat history` — names the failure mode being defended against.

The *naming* of the failure mode (`future sessions do not depend on chat history`) is the most distinctive element. Most frameworks assume agents will reuse chat context; OpenSpec's design assumes context is *transient* and durable knowledge must be externalized.

## Failure Mode Analysis

### What Goes Wrong Without This
Multi-session work degrades:

1. *Re-derivation cost*: a future session asks "what's the right approach for the workspace foundation?" and gets a fresh agent that has no memory of last session's POC analysis. The agent re-investigates from scratch (~30+ minutes wasted).
2. *Inconsistent decisions*: the user's mental model of "what we decided" diverges from the agent's, because the agent doesn't have access to the prior session's reasoning trail.
3. *Lost-rationale problem*: future readers (humans or agents) can see *what* was done but not *why*. The chat history that contained the why is unavailable.
4. *Phantom commitments*: an earlier session committed to an approach (verbally, in chat); a later session re-opens the question without knowing the commitment exists.

The capture-direction addresses all four by routing decisions and findings into artifact files that are version-controlled, retrievable, and structured.

The framing `chat history is unreliable storage` is OpenSpec's deepest design statement about agentic work. The whole framework — proposals, specs, design.md, tasks.md, archived changes — exists to externalize durable knowledge from chat into files.

### How Common Is This Failure
The framework treats this as central. The README's opening framing ("AI coding assistants are powerful but unpredictable when requirements live only in chat history") and the explicit fresh-agent entry point document indicate that cross-session continuity is a primary concern.

### Model Specificity
Universal. All LLMs lose context across sessions. The interception applies broadly.

## Layering

### Layer Depth
First-order attention director for cross-session work. Meta-layered with the entire OpenSpec artifact lifecycle — proposals, specs, design.md, and tasks.md *are* the durable findings. The capture-direction pulls knowledge into the structures the rest of the framework processes.

### Related Interceptions
- `open-spec--failure-mode-countermeasure--anti-context-loss-via-continuity-direction` — alternative framing of this same rule as failure-mode countermeasure (this entry catalogs the attention-director form)
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader pattern (state lives outside the agent, in queryable surfaces)

### Guards Pattern
Guards the *artifact-as-decision-history* pattern (per `onboard.ts:438-439`). Without externalization, the archive value of OpenSpec is undermined — there's nothing to archive if findings stay in chat.

### Based On Assumption
- Chat history is transient and unreliable as a storage medium
- Future sessions cannot consult this session's chat
- Externalization friction is worth more than re-derivation cost
- Structured capture (the four-bucket scaffold) is more reusable than free-form notes

## Effectiveness

### Evidence of Effectiveness
- The dedicated entry-point document (`WORKSPACE_REIMPLEMENTATION_START_HERE.md`) is itself an artifact-of-the-direction — the framework practices what it preaches.
- The grep-friendly framing (line 5: "This is the grep-friendly entry point") is calibrated for *agent* discoverability, not just human readability.
- The four-bucket scaffold provides a concrete capture template, removing the friction of "how do I structure this?"
- Cross-references to `WORKSPACE_REIMPLEMENTATION_DIRECTION.md` and the roadmap README establish a multi-document continuity surface.

### Potential Weaknesses
- The direction is in a single document for a single workstream (workspace reimplementation); it doesn't generalize automatically to other multi-session work.
- The capture template assumes POC-style work; other work shapes (greenfield design, debugging) don't fit the four buckets.
- Compliance is voluntary — the agent must remember to capture during the session, which is exactly the kind of decision that LLMs sometimes forget under load.
- No structural enforcement that captured findings are actually re-loaded next session; depends on next-session agent reading the entry-point doc.

### Comparable Approaches
- **BMAD**: status files capture decisions across sessions; OpenSpec uses artifact files (proposal/design) for the same purpose.
- **Spec Kit**: `spec.md` and `plan.md` are the externalization surfaces; OpenSpec generalizes this with a per-change folder containing multiple artifacts.
- **Claude Code**: memory files (`CLAUDE.md`) serve a similar persistence purpose at the agent-level rather than the project-level.
- **Superpowers**: skills are persistent procedural memory; OpenSpec's continuity-capture targets *declarative* memory (findings, decisions) into artifact files.
- **GSD**: `gsd.md` config + plan files are the persistence surface; OpenSpec's per-change artifact set is structurally richer (multiple types of durable record per change).
