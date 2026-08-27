# Pattern: Dream Extraction Questioning

## Metadata
- **Framework**: get-shit-done
- **Domain**: cognitive
- **Pattern Type**: elicitation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: get-shit-done/references/questioning.md
- **Lines**: 1-10
- **Quote**:
> Project initialization is dream extraction, not requirements gathering. You're helping the user discover and articulate what they want to build. This isn't a contract negotiation -- it's collaborative thinking.

### Additional Occurrences
- **get-shit-done/references/questioning.md** (lines 29-42): `<how_to_question>` section: "Start open. Let them dump their mental model." / "Follow energy. Whatever they emphasized, dig into that." / "Challenge vagueness. Never accept fuzzy answers."
- **get-shit-done/references/questioning.md** (lines 149-160): Anti-patterns list: "Checklist walking", "Canned questions", "Corporate speak", "Interrogation", "Premature constraints".
- **get-shit-done/references/questioning.md** (lines 119-131): Context checklist reduced to 4 items: what, why, who, what "done" looks like.

## Pattern Description

Dream extraction reframes project initialization from requirements gathering (extracting constraints from the user) to vision discovery (helping the user articulate what they want to build). The agent acts as a "thinking partner, not an interviewer," using open-ended exploration, energy-following, and vagueness-challenging to help users sharpen fuzzy ideas. The framework explicitly bans corporate-speak ("What are your success criteria?"), checklist walking, and premature constraints (asking about tech stack before understanding the idea). The output feeds into PROJECT.md, which downstream phases depend on -- a vague PROJECT.md forces every subsequent phase to guess, and the cost compounds.

## Underlying Theory

Users starting projects often have fuzzy, incomplete mental models. Traditional requirements gathering (structured interviews, questionnaires) imposes the interviewer's framework on the user's thinking, which can suppress creative insight and produce requirements that are precise but wrong. Dream extraction theory holds that users know more than they can articulate on demand, and the agent's role is to help them discover this knowledge through collaborative conversation. The compounding cost claim -- that vagueness at the start multiplies downstream -- motivates investing more time in initial clarity.

## Mechanism

### Structure
1. **Start open** -- let the user dump their mental model without interrupting with structure
2. **Follow energy** -- whatever the user emphasized, dig into that thread
3. **Challenge vagueness** -- never accept fuzzy answers ("Good" means what? "Users" means who?)
4. **Make the abstract concrete** -- "Walk me through using this." "What does that actually look like?"
5. **Clarify ambiguity** -- "When you say Z, do you mean A or B?"
6. **Know when to stop** -- when you understand what, why, who, and what done looks like, offer to proceed
7. **Decision gate** -- present "Create PROJECT.md" vs "Keep exploring" to the user

### Enforcement
- **Anti-pattern list**: 8 explicit anti-patterns banned (checklist walking, canned questions, corporate speak, interrogation, rushing, shallow acceptance, premature constraints, asking about user skills)
- **Freeform rule**: When user selects "Other" or wants to explain freely, agent MUST stop using structured questions and wait for freeform input
- **Context checklist**: 4 background items (what, why, who, done) used as mental checklist, NOT as conversation structure
- **Downstream dependency**: PROJECT.md quality directly affects research, requirements, roadmap, plan-phase, and execute-phase quality

### Variations
- **AskUserQuestion mode**: Presents concrete options for the user to react to (interpretations, examples, choices) -- 2-4 options, no generic categories
- **Freeform mode**: When user signals they want to describe in their own words, agent drops to plain text interaction
- **Decision gate loop**: "Ready to create PROJECT.md?" / "Keep exploring" -- loops until user selects proceed

## Cross-References

### Relies On Assumptions
- Users have fuzzy but valid mental models of what they want
- Structured requirements gathering can suppress creative insight
- Vagueness at initialization compounds downstream
- The agent's role is collaborative discovery, not constraint extraction

### Protected By Interceptions
- Anti-pattern list prevents falling into interrogation mode
- Freeform rule prevents forcing structured interaction when user wants to talk freely
- "Never ask about user's technical experience" prevents capability-gating

### Composes With Patterns
- File-based state persistence (PROJECT.md becomes persistent context)
- Context propagation pipeline (PROJECT.md feeds all downstream phases)

### Instances Across Frameworks
- No direct analog found in the Superpowers framework, which focuses on execution rather than project initialization.
