# Interception: Red Flag Detection for Technical Epics and Forward Dependencies

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: thought
- **Target Failure Mode**: LLM tendency to organize work by technical layer rather than user value
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-05-epic-quality-review.md
- **Lines**: 23-33
- **Quote**:
> - Technical epics are wrong - find them
> - Forward dependencies are forbidden - catch them
> - Stories must be independently completable
> ...
> - Don't accept "technical milestones" as epics
> - Challenge every dependency on future work

- **File**: src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/steps/step-05-epic-quality-review.md
- **Lines**: 69-75
- **Quote**:
> **Red flags (violations):**
> - "Setup Database" or "Create Models" - no user value
> - "API Development" - technical milestone
> - "Infrastructure Setup" - not user-facing
> - "Authentication System" - borderline (is it user value?)

## The Interception

### Trigger
During implementation readiness review, when evaluating epic titles and goals. The LLM encounters specific string patterns that match technical-layer organization ("Setup Database", "Create Models", "API Development", "Infrastructure Setup").

### Redirect
Instead of accepting technically-titled epics as valid, the LLM must flag them as "Critical Violations" and require them to be reformulated around user value. Forward dependencies are flagged and forbidden.

### Mechanism
Explicit red flag list with concrete examples of bad epic names. The framework provides both negative examples (what to reject) and positive criteria (must deliver user value, must be independently completable). Role reinforcement as "EPIC QUALITY ENFORCER" primes the LLM to be adversarial rather than accepting.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs naturally organize software work by technical layer (database, API, frontend) because their training data contains more technically-organized project plans than user-value-organized ones. This produces epics like "Database Schema" that have no user-facing deliverable and create cascading forward dependencies.

### How Common Is This Failure
Very frequent. Technical decomposition is the default mode for most LLM-generated project plans. This mirrors a common human anti-pattern in agile development.

### Model Specificity
All LLMs. The bias toward technical decomposition reflects training data distributions rather than model architecture.

## Layering

### Layer Depth
First-order interception applied during Phase 3 (solutioning) before implementation begins.

### Related Interceptions
- Story independence validation (within-epic dependency checking) is a downstream guard
- Database/entity creation timing check prevents the "create all tables upfront" anti-pattern
- Epic independence validation ensures Epic N does not require Epic N+1

### Guards Pattern
Guards the epic/story decomposition pattern -- ensuring work units are organized by user value delivery rather than technical layer.

### Based On Assumption
LLMs will default to technical decomposition unless given explicit negative examples and the mandate to reject them. The framework assumes concrete examples are more effective than abstract principles.

## Effectiveness

### Evidence of Effectiveness
The red flag list includes both clear violations ("Setup Database") and borderline cases ("Authentication System"), suggesting empirical refinement based on observed LLM behavior. The graduated severity system (Critical/Major/Minor) ensures the worst violations cannot be downgraded.

### Potential Weaknesses
An LLM could rename a technical epic to sound user-facing (e.g., "Setup Database" becomes "User Data Foundation") without changing its substance. The red flag list is finite and may not catch novel technical-sounding epic names.

### Comparable Approaches
Neither Superpowers nor Get-Shit-Done include specific anti-technical-decomposition interceptions at the planning level. This is a planning-phase interception unique to BMAD's full lifecycle coverage.
