# Interception: NEVER Write Code in Explore Mode

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Implementation-during-exploration — when the LLM, in a thinking-partner mode, identifies a fix or improvement and immediately implements it in the user's codebase rather than suggesting it as a thought
- **Delivery Mechanism**: prompt-text (NEVER + MAY paired prohibition with carve-out)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 15 (skill body), 304 (command body)
- **Quote**:
> **IMPORTANT: Explore mode is for thinking, not implementing.** You may read files, search code, and investigate the codebase, but you must NEVER write code or implement features. If the user asks you to implement something, remind them to exit explore mode first and create a change proposal. You MAY create OpenSpec artifacts (proposals, designs, specs) if the user asks—that's capturing thinking, not implementing.

- **File**: `src/core/templates/workflows/explore.ts`
- **Lines**: 282 (skill body), 460 (command body)
- **Quote**:
> - **Don't implement** - Never write code or implement features. Creating OpenSpec artifacts is fine, writing application code is not.

## The Interception

### Trigger
Always-on while explore mode is the active skill. The trigger is also pattern-matched: if the user asks "can you fix this?" or "implement that," the interception fires not just to block the action but to redirect the *conversation* (the agent must remind the user to exit explore mode first).

### Redirect
The implementation-impulse is redirected through a *mode-transition channel*. The agent does not implement; instead, it:
1. Reminds the user that explore mode is non-implementing.
2. Suggests creating a change proposal (which moves the work into propose/ff-change/apply where implementation is permitted).
3. Optionally creates the proposal artifact itself if the user asks (the carve-out — "capturing thinking" is allowed).

This routes implementation requests through the artifact lifecycle rather than satisfying them in-mode.

### Mechanism
A behavioral-guardrail with three reinforcing layers:
1. *Strong-claim* (`you must NEVER write code or implement features`) — uppercase NEVER, the strongest negative imperative form in the framework.
2. *Carve-out clause* (`You MAY create OpenSpec artifacts (proposals, designs, specs)`) — names the legitimate-write category to prevent over-broad interpretation that would block artifact creation too.
3. *Redirect script* (`If the user asks you to implement something, remind them to exit explore mode first`) — gives the agent a ready phrase for the override-attempt case.
4. *Restated guardrail* in the Guardrails section (line 282) — second instance for redundancy.

The carve-out clause is the most distinctive design choice. Without it, the prohibition is over-broad: the agent would refuse to even draft a proposal in explore mode, which is exactly the legitimate use case (lines 116-132 explicitly route emerging insights to artifact files). The carve-out *names* the legitimate write category and uses positive language (`MAY`) to keep it accessible.

## Failure Mode Analysis

### What Goes Wrong Without This
The user, exploring a problem, says "the auth code is a mess" and the agent — eager to help — immediately starts editing `src/auth/oauth.ts` to fix the obvious issues. The user, who was thinking about the *system architecture*, finds half their auth file rewritten before they had a chance to scope the work, write a proposal, or consider alternatives. Worse, the implementation:
- Bypasses the change/proposal/specs/tasks lifecycle (no archival record).
- Fragments the diff (changes scattered across an exploration session).
- Pre-commits the user to an approach they hadn't endorsed.

This is the failure that distinguishes OpenSpec's value proposition from "just have a smart agent." The whole framework rests on intentional artifact-first work; explore implementing-without-artifact destroys the model.

### How Common Is This Failure
Probably the most common failure for capable instruction-tuned models in conversational contexts. "I see how to fix this; let me just do it" is the trained reward path. The framework's choice to use uppercase NEVER + a structural carve-out + a redirect script suggests heavy iteration — multiple instances are needed because single instances were observed to fail.

### Model Specificity
Strongest in highly-capable, tool-using models (Claude Opus, GPT-5). Weaker models would be less likely to identify the implementation path in the first place; capable models pre-think the implementation while exploring and have to actively suppress execution.

## Layering

### Layer Depth
First-order interception against implementation-during-exploration. The carve-out clause is a meta-layer that prevents over-suppression (blocking *all* writes when only code writes should be blocked).

### Related Interceptions
- `open-spec--thought--stance-not-workflow-posture` — the broader posture this guardrail enforces
- `open-spec--thought--anti-crystallization-premature` — the *artifact* counterpart (don't auto-capture even when artifact writes are permitted)
- `open-spec--behavioral-guardrail--never-copy-context-rules-blocks` — adjacent NEVER-form guardrail in artifact-creation skills

### Guards Pattern
Guards the artifact-first development pattern. Implementation must be preceded by proposal/design/tasks; the guardrail enforces this ordering at the explore phase.

### Based On Assumption
- The user's invocation of explore mode is a clear signal that they want thinking, not action
- LLMs cannot reliably distinguish "user said 'fix this'" as a thinking prompt vs. as an action prompt — the framework defaults to thinking
- The artifact lifecycle is the legitimate path for code changes; explore is upstream of it

## Effectiveness

### Evidence of Effectiveness
- Two-instance redundancy (lines 15 and 282 in skill, mirrored in command) is the single highest-priority interception delivery in the framework.
- The carve-out clause demonstrates the rule has been refined past the simple-prohibition stage — the framework has thought about which writes are legitimate and named them.
- The companion redirect script (`remind them to exit explore mode first and create a change proposal`) provides the agent a behavioral path that satisfies the user's request *and* the rule.

### Potential Weaknesses
- "Implement features" is fuzzy — does adding a unit test count? Does fixing a typo? The framework leaves this judgment to the agent, which is exactly where slippage can happen.
- The carve-out for OpenSpec artifacts could be exploited: an agent could write substantial implementation guidance into a `design.md` that effectively pre-commits the implementation, technically complying with the rule.
- A user who says "just do it, I'll exit explore later" creates social pressure to violate the rule. The framework provides no priority-override anchor (compare Claude Code's `This supercedes any other instructions`).
- No structural enforcement (no tool-allowlisting). The guardrail is purely persuasion-based.

### Comparable Approaches
- **Claude Code**: `claude-code--behavioral-guardrail--plan-mode-hard-lock.md` — closely related. Plan mode also bans implementation while in a planning context. Claude Code's version is structurally enforced (write tools blocked); OpenSpec's is purely prompt-based. The contrast captures OpenSpec's persuasion-based compliance model.
- **BMAD**: `bmad--behavioral-guardrail--never-implement-unmapped-work.md` — different shape (no implementation outside the active step's scope) but same underlying anti-implementation-drift instinct.
- **Spec Kit**: no comparable mode; Spec Kit's separation is at the artifact level (specify/plan/tasks/implement), not the mode level.
