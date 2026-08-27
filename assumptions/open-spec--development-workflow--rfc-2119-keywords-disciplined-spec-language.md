# Assumption: Specs Authored With RFC-2119 Keywords (SHALL/MUST/SHOULD) Are Reliably Testable

## Metadata
- **Framework**: OpenSpec
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: schemas/spec-driven/schema.yaml
- **Lines**: 47-52
- **Quote**:
> Format requirements:
>       - Each requirement: `### Requirement: <name>` followed by description
>       - Use SHALL/MUST for normative requirements (avoid should/may)
>       - Each scenario: `#### Scenario: <name>` with WHEN/THEN format
>       - **CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently.
>       - Every requirement MUST have at least one scenario.

### Supporting Evidence
- **File**: openspec/specs/openspec-conventions/spec.md, lines 73-84 — "WHEN documenting a requirement in a behavioral specification / THEN use a level-3 heading with format `### Requirement: [Name]` / AND immediately follow with a SHALL statement describing core behavior". The convention explicitly demands SHALL.
- **File**: openspec/specs/openspec-conventions/spec.md, lines 80-84 — scenario steps: "use bullet points with bold keywords for steps: GIVEN for initial state (optional) / WHEN for conditions or triggers / THEN for expected outcomes / AND for additional outcomes or conditions" — deliberately Gherkin-flavored.
- **File**: openspec/config.yaml, lines 8-12 — project-level rules add product-language constraints: "Write OpenSpec proposals and specs in user-facing product behavior language / Requirements should describe the experience, observable behavior, and product contract / Avoid implementation-negative SHALL statements when a positive user outcome can express the same rule".
- **File**: openspec/specs/openspec-conventions/spec.md, lines 16-22 — "Behavior-First Specification Boundary: OpenSpec specifications SHALL capture verifiable behavior contracts and avoid internal implementation detail."
- **File**: src/core/templates/workflows/sync-specs.ts, lines 85-97 — the example delta uses SHALL: "The system SHALL do something new." The framework's own examples reinforce the convention.

## The Assumption

OpenSpec assumes that specs written with RFC-2119 keywords (SHALL/MUST/SHOULD/MAY) plus structured Gherkin-flavored scenarios (GIVEN/WHEN/THEN/AND) are reliably testable, parseable, and useful as the contract between intent and implementation. The framework enforces the convention strictly at format level (Zod validator, "exactly 4 hashtags or fail silently") and softly at content level (Use SHALL/MUST for normative; "Every requirement MUST have at least one scenario").

## Why This Is an Assumption

It is a methodological claim that disciplined natural language is sufficient to constrain agent behavior. A framework with a different assumption would either: (a) require formal specs (e.g., TLA+, Alloy) that can be machine-verified, (b) require code-form specs (test cases as primary, prose as commentary), or (c) abandon structured language and let specs be free-form prose. OpenSpec's choice — RFC-2119 + Gherkin — is the most explicit form of "structured English" without going to full formalism. The assumption is that LLMs can both *author* and *read* such specs in a way that meaningfully constrains downstream code.

## Implications

(1) **Verify-change can audit by keyword search.** Verify's "search codebase for keywords related to the requirement" (verify-change.ts:68-69) implicitly assumes requirement names contain searchable terms — true when SHALL statements describe specific capabilities. (2) **Behavior-first orientation.** The convention pushes specs to describe observable outcomes, not internal mechanisms (`openspec/config.yaml` rules: "Avoid implementation-negative SHALL statements when a positive user outcome can express the same rule"). This is a cognitive constraint on what *can* go in a spec. (3) **Scenarios as test cases.** Schema instruction: "Specs should be testable - each scenario is a potential test case" (`schemas/spec-driven/schema.yaml:81`). This is recursive — OpenSpec's own dogfood specs (`openspec-conventions/spec.md`) follow the convention. (4) **Structural enforcement is asymmetric.** "Exactly 4 hashtags" is enforced by the Zod validator (silent-failure prevention at the parser level); "Use SHALL/MUST" is *not* enforced — the framework asks for it but doesn't validate. (5) **The 4-hashtag rule is a brittleness.** "Using 3 hashtags or bullets will fail silently" — the framework openly admits format-drift breaks the system without telling you. The CRITICAL warning is the only defense.

## Dependencies and Conflicts

### Depends On
- The recommended-tier model (Opus 4.5 / GPT 5.2) writes valid SHALL/MUST/MAY/SHOULD usage and 4-hashtag scenario headers reliably.
- Users (or agents) tolerate Gherkin-flavored prose rather than free-form.
- The validator catches malformed cases like duplicate headers, hidden requirements in code blocks (1.3.1 added detection per Phase 1 framework report).

### Conflicts With
- Free-form prose specs that some teams prefer for readability.
- BDD frameworks that require Gherkin in `.feature` files, not embedded in markdown — OpenSpec uses Gherkin-style but in markdown with `####` headers.
- Formal specification languages (TLA+, Z, Alloy) that would give machine-verifiable but harder-to-author specs.
- spec-kit's lighter "user story" + "acceptance scenario" format.

### Related Patterns
- RFC-2119 disciplined language
- Gherkin-flavored scenarios (`#### Scenario:` + WHEN/THEN/AND)
- Behavior-first specification boundary (`openspec-conventions/spec.md:16-22`)
- Header-as-identifier (normalized matching)

### Related Interceptions
- "**CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently." (`schemas/spec-driven/schema.yaml:51`) — silent-failure interception in the schema instruction.
- "Common pitfall: Using MODIFIED with partial content loses detail at archive time" (`schemas/spec-driven/schema.yaml:60`) — anti-misuse interception.

### Theory Linkage
- Strongly supports a Specification Theory toward `formal-translation`: intent must be written in disciplined natural language with specific keywords and structures.
- Reinforces a Compliance Theory toward `structure-based` for the format (4-hashtag rule, Zod validator) but `persuasion-based` for the content discipline (use SHALL not should — not validated).
- Connects to a Quality Theory blending `process-correct` (you used the right structure) with `outcome-correct` (the scenarios are testable).
