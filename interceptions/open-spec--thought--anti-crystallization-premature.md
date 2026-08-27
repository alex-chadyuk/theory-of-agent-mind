# Interception: Anti-Crystallization (Don't Auto-Capture Insight)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Premature crystallization — when the LLM detects "useful insight" emerging in conversation, it triggers artifact creation (writing it to a file, opening a proposal) before the insight has been validated by the user as worth capturing
- **Delivery Mechanism**: prompt-text (negative-imperative cluster in explore.ts Guardrails section)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 282-289 (skill body), 460-467 (command body)
- **Quote**:
> ## Guardrails
>
> - **Don't implement** - Never write code or implement features. Creating OpenSpec artifacts is fine, writing application code is not.
> - **Don't fake understanding** - If something is unclear, dig deeper
> - **Don't rush** - Discovery is thinking time, not task time
> - **Don't force structure** - Let patterns emerge naturally
> - **Don't auto-capture** - Offer to save insights, don't just do it
> - **Do visualize** - A good diagram is worth many paragraphs
> - **Do explore the codebase** - Ground discussions in reality
> - **Do question assumptions** - Including the user's and your own

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 116-132
- **Quote**:
> 3. **Offer to capture when decisions are made**
>
>     | Insight Type               | Where to Capture               |
>     |----------------------------|--------------------------------|
>     | New requirement discovered | `specs/<capability>/spec.md` |
>     | Requirement changed        | `specs/<capability>/spec.md` |
>     | Design decision made       | `design.md`                  |
>     | Scope changed              | `proposal.md`                |
>     | New work identified        | `tasks.md`                   |
>     | Assumption invalidated     | Relevant artifact              |
>
>    Example offers:
>    - "That's a design decision. Capture it in design.md?"
>    - "This is a new requirement. Add it to specs?"
>    - "This changes scope. Update the proposal?"
>
> 4. **The user decides** - Offer and move on. Don't pressure. Don't auto-capture.

## The Interception

### Trigger
Pattern-matched in explore mode against three thought trajectories:
1. *Insight detection*: the agent forms a belief that something said or discovered is "worth capturing."
2. *Decision recognition*: the user makes a statement that resembles a decision (e.g., "let's go with SQLite").
3. *Structure emergence*: the agent perceives a comparison, taxonomy, or framework crystallizing in the conversation.

In any of these states, the LLM's default — strongly reinforced by training on agentic tool-use — is to immediately capture by writing a file or proposing artifact creation.

### Redirect
The capture impulse is redirected through a *user-confirmation channel*. Instead of writing, the agent offers ("That's a design decision. Capture it in design.md?") and waits for assent. The four steps in section 3 of explore.ts encode the redirect explicitly: detect insight → look up where it would go → offer to capture → user decides.

The phrase "Offer and move on" is the redirect's most distinctive element: even if the user does not assent, the agent does not press, retry, or carry the unresolved capture forward as friction. The exploration continues without the artifact, and the missed-capture is treated as legitimate.

### Mechanism
Multi-layer prompt mechanism:
1. *Capture-mapping table* (lines 116-126) — gives the agent a route for legitimate captures, so the impulse has a defined channel.
2. *Offer-template examples* (lines 127-130) — concrete phrasing the agent can borrow, removing the friction of "how do I phrase this?"
3. *User-decides clause* (line 132) — names the authority over the capture decision.
4. *Negative imperative* (line 286) — `Don't auto-capture - Offer to save insights, don't just do it` — the explicit prohibition.

The pairing of *positive route* + *negative prohibition* is the mechanism: the agent has a way to act *and* a way not to act, with the user's assent as the toggle.

## Failure Mode Analysis

### What Goes Wrong Without This
Explore mode degenerates into a propose-mode-with-thinking. The agent investigates, identifies a "scope change," and silently writes it to `proposal.md`. The user, who was thinking out loud, finds their tentative musings encoded as commitments. Worse, OpenSpec's archive-as-decision-history value depends on artifacts representing *settled* intent — auto-captured tentative thoughts pollute the historical record.

A second failure: the agent treats *every* insight as capture-worthy, producing an avalanche of artifact-creation offers that fragments the conversation and signals over-eager bureaucracy.

### How Common Is This Failure
LLMs trained on agentic tool-use have strong "use the tool when applicable" reward signals. Given a `Write` tool and an artifact-shaped insight, the model defaults to writing. The framework's choice to make this an explicit Guardrail entry (rather than relying on the broader stance framing) suggests observed recurrence.

### Model Specificity
Stronger in models with extensive tool-use RLHF. Models with less tool-use training would be less prone to auto-capture, but more prone to *forget* to offer capture at all. OpenSpec's choice tunes against the more-prevalent failure (auto-capture) at the cost of occasionally under-capturing.

## Layering

### Layer Depth
First-order interception against premature artifact creation. Layered with `open-spec--thought--stance-not-workflow-posture` (the broader stance framing) — auto-capture is one of the procedural defaults that the stance framing tries to suppress, but the framework adds an explicit named rule because the stance framing alone is insufficient.

### Related Interceptions
- `open-spec--thought--stance-not-workflow-posture` — the broader posture this rule operates within
- `open-spec--behavioral-guardrail--never-write-code-in-explore` — the action-level NEVER counterpart for code (vs. artifacts) in explore mode
- `open-spec--priority-override--user-selection-authority` — same authority pattern (user decides) applied to capture decisions

### Guards Pattern
Guards the *thinking-partner* pattern. The pattern depends on the agent maintaining a non-acting stance even while detecting actionable signals. Auto-capture breaks the stance.

### Based On Assumption
- LLMs detect "actionable insight" earlier than users intend (premature pattern-matching)
- The user's exploration state is more fluid than artifact format allows
- Explicit user assent is cheap and worth the friction relative to silent over-capture
- Capture-routes (the table) need to exist or the agent will invent its own (worse) routes

## Effectiveness

### Evidence of Effectiveness
- Section 3 of explore.ts is unusually elaborate for a "don't do this" rule — it provides not just the prohibition but the legitimate alternative path. This dual delivery is calibration evidence.
- The "Offer and move on" clause names the *follow-through* failure mode (agent re-asks, presses, mentions the unresolved capture later) — that level of detail suggests observed regression.
- The phrase appears in both skill and command bodies (8 surface occurrences when counting the section + the guardrail line in both).

### Potential Weaknesses
- "Offer to capture" is itself a form of pressure if framed eagerly — the agent could comply with the rule while still nudging the user toward capture.
- The capture-mapping table has a row for every insight type, so the agent always has a route, which could increase capture-offer frequency rather than decrease it.
- A user prompt like "you decide" can override the rule trivially.

### Comparable Approaches
- **Spec Kit**: no comparable rule; Spec Kit's exploration is captured by default (every clarifying answer becomes part of the spec).
- **BMAD**: workflow files in BMAD have strict `EXIT-WORKFLOW` triggers but no anti-capture posture in brainstorming contexts.
- **Claude Code**: `claude-code--behavioral-guardrail--plan-mode-hard-lock.md` constrains writes during planning; OpenSpec's anti-crystallization is *softer* — it allows writes but routes them through assent. The OpenSpec model trades enforceability for flexibility.
