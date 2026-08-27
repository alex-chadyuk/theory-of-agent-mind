# Assumption: LLMs Will Inject Implementation Details into Specifications Unless Explicitly Prevented

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 252-255
- **Quote**:
> ## Quick Guidelines
>
> - Focus on **WHAT** users need and **WHY**.
> - Avoid HOW to implement (no tech stack, APIs, code structure).
> - Written for business stakeholders, not developers.

### Supporting Evidence
- **File**: spec-driven.md, lines 169-178 — "**Preventing Premature Implementation Details**: The feature specification template explicitly instructs: Focus on WHAT users need and WHY / Avoid HOW to implement (no tech stack, APIs, code structure). This constraint forces the LLM to maintain proper abstraction levels."
- **File**: templates/commands/specify.md, lines 126-148 — Spec quality checklist includes: "No implementation details (languages, frameworks, APIs)" as first validation item.
- **File**: templates/commands/specify.md, lines 289-310 — Success criteria guidelines explicitly prohibit technology-specific metrics: "Bad examples (implementation-focused): 'API response time is under 200ms' / 'Database can handle 1000 TPS' / 'React components render efficiently' / 'Redis cache hit rate above 80%'"
- **File**: templates/spec-template.md, lines 87-97 — Functional requirements template uses technology-agnostic language: "System MUST [specific capability]" with no framework references.

## The Assumption

Spec Kit assumes that LLMs have a strong tendency to prematurely introduce implementation details (specific technologies, frameworks, API designs, database schemas) into feature specifications that should remain technology-agnostic. The framework addresses this through multiple reinforcing mechanisms: explicit "WHAT not HOW" instructions, validation checklists that flag implementation details, success criteria guidelines with good/bad examples, and template structures that use technology-agnostic language. The separation is treated as a binary: specifications are strictly WHAT/WHY, plans are strictly HOW.

## Why This Is an Assumption

This is a behavioral claim about LLM generation tendencies. When asked to describe a feature, LLMs often draw on their training data which heavily mixes requirements with implementation details (since most documentation does the same). The strength of this tendency likely varies by model and context. A framework making a different assumption might allow specifications to include implementation hints or technical constraints upfront, treating the what/how separation as a spectrum rather than a binary. Some agile methodologies intentionally blend requirements and technical constraints in user stories.

## Implications

The strict what/how separation creates a clean two-phase workflow: specify produces business-oriented documents, plan produces technical documents. This makes specifications more durable (they survive technology changes) and more accessible (non-technical stakeholders can review them). However, it also means that obvious technical constraints that users know upfront (e.g., "must work with our existing PostgreSQL database") cannot be captured in the specification phase — they must wait for the plan phase, potentially creating frustration for technically-oriented users.

## Dependencies and Conflicts

### Depends On
- The what/how distinction is meaningful and maintainable for all types of features
- Technology-agnostic specifications are genuinely more valuable than technology-aware ones
- Users understand and accept the separation (technical users may push back)
- The plan command can correctly introduce implementation details deferred from specification

### Conflicts With
- Agile approaches that include technical constraints in user stories
- Technically-oriented users who want to specify technology choices upfront
- Features where the "what" is inherently technical (e.g., "add PostgreSQL read replicas")

### Related Patterns
- What/How separation pattern (specification vs. plan)
- Abstraction level enforcement through template constraints
- Good/Bad example pattern for training LLM output calibration

### Related Interceptions
- Spec quality checklist: "No implementation details (languages, frameworks, APIs)"
- Success criteria guidelines with explicit bad examples
- Template structure that provides no technology-specific fields in spec-template.md

### Theory Linkage
- The what/how conflation may be a manifestation of LLM "training data bleed" — the models reproduce the mixed-concern documents they were trained on rather than maintaining clean abstraction boundaries.
