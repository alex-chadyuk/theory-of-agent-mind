# Pattern: Elicitation Loop Refinement

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: iterative-refinement
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/core-skills/bmad-advanced-elicitation/SKILL.md
- **Lines**: 35-137
- **Quote**:
> ### Step 1: Method Registry Loading
>
> **Action:** Load and read `./methods.csv` and '{project-root}/_bmad/_config/agent-manifest.csv'
> [...]
> #### Smart Selection
>
> 1. Analyze context: Content type, complexity, stakeholder needs, risk level, creative potential
> 2. Parse descriptions: Understand each method's purpose from the rich descriptions in CSV
> 3. Select 5 methods: Choose methods that best match the context based on their descriptions
> 4. Balance approach: Include mix of foundational and specialized techniques as appropriate
> [...]
> - **Critical loop behavior:** Always re-offer the 1-5,r,a,x choices after each method execution
> - Continue until user selects 'x' to proceed with enhanced content
> - Each method application builds upon previous enhancements
> - **Iterative enhancement:** Each selected method (1-5) should:
>   1. Apply to the current enhanced version of the content
>   2. Show the improvements made
>   3. Return to the prompt for additional elicitations or completion

### Additional Occurrences

**Quick-dev spec edit loop** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 27-31):
> Present summary. [...] HALT and ask human: `[A] Approve` | `[E] Edit`
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. [...]
> - **E**: Apply changes, then return to CHECKPOINT 1.

**Create-story question deferral** (src/bmm-skills/4-implementation/bmad-create-story/workflow.md, line 11):
> - SAVE QUESTIONS: If you think of questions or clarifications during analysis, save them for the end after the complete story is written

## Pattern Description

BMAD implements iterative refinement through structured loops that allow progressive deepening of content quality. The elicitation skill provides a menu-driven loop where the user can apply diverse analytical methods (Socratic questioning, first principles, pre-mortem, red team, etc.) one at a time to the current content, with each application building on previous enhancements.

The loop has important structural properties:
- **User-controlled iteration**: The user decides when to stop (via 'x'), not the agent
- **Method diversity**: Smart selection balances foundational and specialized techniques
- **Cumulative enhancement**: Each method operates on the latest enhanced version
- **Reshuffle capability**: The user can request 5 new method options if none seem relevant
- **Integration**: When invoked from another workflow, enhanced content replaces the original section

## Underlying Theory

Single-pass content generation by LLMs produces output that satisfies surface requirements but often lacks depth, nuance, or resistance to edge cases. Iterative application of different analytical lenses (risk analysis, stakeholder perspective, first principles, etc.) systematically deepens content quality by forcing the LLM to reconsider its output from angles it would not naturally explore.

The CSV-based method registry externalizes the set of available analytical techniques, making them composable and extensible rather than hardcoded into the prompt.

## Mechanism

### Structure
1. Load method registry from CSV (categories, descriptions, output patterns)
2. Analyze current context to select 5 relevant methods
3. Present numbered menu with reshuffle [r], list-all [a], and proceed [x] options
4. On method selection: apply method to current content, show improvements
5. Ask user to approve changes (y/n/other)
6. Re-present menu for further elicitation
7. On 'x': return enhanced content to invoking workflow

### Enforcement
- "Always re-offer the 1-5,r,a,x choices after each method execution"
- User must explicitly select 'x' to exit the loop
- Each application must show the improvements made
- Content preservation: track all enhancements during elicitation

### Variations
- **Elicitation skill**: Full menu-driven loop with method registry, reshuffle, list-all
- **Quick-dev checkpoint**: Binary approve/edit loop at spec approval
- **PRD/architecture workflows**: Step-level menus with Continue/Edit options
- **Create-story**: Deferred questions -- saves questions during analysis and presents them after story creation, inverting the loop (build first, refine after)

## Cross-References

### Relies On Assumptions
- Single-pass generation produces shallow content
- Different analytical methods reveal different aspects of quality
- Users can meaningfully evaluate and direct enhancement iterations
- Cumulative enhancement produces better results than single-method application

### Protected By Interceptions
- User-controlled exit prevents infinite enhancement loops
- Method diversity via CSV prevents repetitive application of the same lens
- Explicit approve/reject cycle prevents unwanted changes

### Composes With Patterns
- Anti-bias protocol (method diversity forces orthogonal perspectives)
- Checkpoint-gated progression (approve/edit gates within loops)
- Perspective-taking roundtable (party members can join elicitation)

### Instances Across Frameworks
- **Get-Shit-Done**: dream-extraction-questioning uses structured questioning to elicit requirements but without a method registry or reshuffle capability
- **Superpowers**: No direct equivalent; brainstorming explores but does not use a formal method registry
- BMAD's CSV-based method registry with smart selection is unique in externalizing and making analytical techniques composable
