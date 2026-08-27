# Pattern: What-Not-How Cognitive Framing

## Metadata
- **Framework**: Spec Kit
- **Domain**: cognitive
- **Pattern Type**: perspective-taking
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 252-255
- **Quote**:
> - Focus on **WHAT** users need and **WHY**.
> - Avoid HOW to implement (no tech stack, APIs, code structure).
> - Written for business stakeholders, not developers.

### Additional Occurrences
- **spec-driven.md, lines 169-178**: `Preventing Premature Implementation Details... This constraint forces the LLM to maintain proper abstraction levels. When an LLM might naturally jump to "implement using React with Redux," the template keeps it focused on "users need real-time updates of their data."`
- **templates/spec-template.md, lines 86-97**: Requirements use MUST language for capabilities ("System MUST [specific capability]") without mentioning implementation
- **templates/commands/specify.md, lines 126-131**: Specification quality checklist includes `- [ ] No implementation details (languages, frameworks, APIs)` and `- [ ] Written for non-technical stakeholders`
- **templates/commands/specify.md, lines 288-309**: Success criteria guidelines mandate technology-agnostic outcomes with explicit good/bad examples

## Pattern Description

Spec Kit enforces a strict cognitive boundary between specification (WHAT users need) and planning (HOW to implement). During the `/speckit.specify` phase, the agent is explicitly prohibited from mentioning technology stacks, APIs, code structure, or implementation details. Success criteria must be "technology-agnostic and measurable." The framework provides concrete examples of bad criteria ("API response time is under 200ms") versus good criteria ("Users see results instantly") to train this distinction.

This is not merely a stylistic preference -- it is enforced through a quality validation checklist that runs after spec generation, checking for implementation detail leakage. The audience framing ("Written for business stakeholders, not developers") provides an additional cognitive anchor.

## Underlying Theory

LLMs naturally conflate specification and implementation because their training data contains documents where these concerns are mixed. When asked to describe a feature, an LLM will often jump to "use React with a Redux store" rather than staying at "users need real-time updates." This premature binding to implementation details creates specifications that are:
1. Fragile -- changing the tech stack invalidates the spec
2. Biased -- the first implementation idea dominates subsequent thinking
3. Untestable -- success criteria tied to implementation cannot be verified independently

The What/How separation forces the agent to reason at the right abstraction level before descending into implementation details, which happens later in the plan phase.

## Mechanism

### Structure
1. Agent receives feature description from user
2. Agent must extract: actors, actions, data, constraints (not technologies)
3. Agent generates specification using WHAT language: "System MUST [capability]"
4. Agent generates success criteria using technology-agnostic measures
5. Quality validation checklist checks for implementation detail leakage
6. If validation fails: agent must remove implementation details and re-validate (up to 3 iterations)
7. Only in the subsequent /speckit.plan command does implementation detail become appropriate

### Enforcement
- Hard-coded quality checklist item: "No implementation details (languages, frameworks, APIs)"
- Audience framing: "Written for business stakeholders, not developers"
- Success criteria guidelines with explicit good/bad examples
- Iterative validation loop (max 3 iterations) to correct leakage

### Variations
- The plan.md template deliberately inverts this -- its Technical Context section requires specific technology choices (Language/Version, Primary Dependencies, Storage, Testing framework)
- This creates a clear phase boundary: spec = WHAT, plan = HOW

## Cross-References

### Relies On Assumptions
- That separating WHAT from HOW produces better specifications
- That LLMs need explicit constraint to maintain this separation
- That specifications should be stable across implementation changes

### Protected By Interceptions
- The quality validation checklist actively scans for implementation detail leakage
- The iterative correction loop (max 3 attempts) forces remediation

### Composes With Patterns
- spec-kit--organizational--linear-pipeline-with-soft-gates (the spec phase precedes the plan phase)
- spec-kit--organizational--artifact-cascade (spec.md constrains plan.md, not vice versa)

### Instances Across Frameworks
- Unique to Spec Kit in its rigor. Superpowers and Get-Shit-Done do not enforce a spec/plan separation at this level.

### Theory Linkage
Implements the software engineering principle of "separation of concerns" applied to the cognitive process itself. Related to Jackson's problem frames methodology, which insists on understanding the problem domain before proposing solution-domain constructs.

## Economic Attributes
- **Cost Tier**: medium -- the iterative validation adds token cost but prevents downstream rework
- **When to Skip**: For trivial features where the implementation is obvious and a single phase suffices
- **Tradeoff**: Slower specification phase in exchange for specifications that remain valid across implementation pivots
