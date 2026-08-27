# Pattern: Behavior-First Specification Reasoning

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: perspective-taking
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/openspec/specs/openspec-conventions/spec.md`
- **Lines**: 16-22
- **Quote**:
> ### Requirement: Behavior-First Specification Boundary
> OpenSpec specifications SHALL capture verifiable behavior contracts and avoid internal implementation detail.
>
> #### Scenario: Writing behavior requirements
> - **WHEN** documenting a capability in `spec.md`
> - **THEN** requirements focus on externally observable behavior, interfaces, error handling, and constraints
> - **AND** scenarios remain testable or explicitly verifiable
>
> #### Scenario: Avoiding implementation leakage
> - **WHEN** details involve concrete library choices, class/function structure, or execution mechanics
> - **THEN** those details SHALL be documented in `design.md` or `tasks.md` instead of behavioral requirements

### Additional Occurrences
- `OpenSpec/openspec/config.yaml:8-12` — project-level rule, injected into every artifact creation: "Write OpenSpec proposals and specs in user-facing product behavior language / Requirements should describe the experience, observable behavior, and product contract / Avoid implementation-negative SHALL statements when a positive user outcome can express the same rule / Put internal mechanisms in design.md or tasks.md unless the mechanism is itself part of the user-facing contract".
- `OpenSpec/openspec/config.yaml:25-26` (rules.specs): "Prefer user-facing product behavior and observable outcomes over internal implementation mechanics / Include HOW details only when the mechanism is part of the product contract".
- `OpenSpec/schemas/spec-driven/schema.yaml:9-27` (proposal instruction): "Focus on the 'why' not the 'how' - implementation details belong in design.md."
- `OpenSpec/schemas/spec-driven/schema.yaml:34-81` (specs instruction): "Specs should be testable - each scenario is a potential test case."
- `OpenSpec/openspec/specs/openspec-conventions/spec.md:65-92` — `Structured Format for Behavioral Specs` requirement enforces `### Requirement:` + `#### Scenario:` + GIVEN/WHEN/THEN/AND syntax as the *grammar* of behavior reasoning.

## Pattern Description

When the agent is asked to author a spec, it must adopt a **behavioral perspective**: requirements describe what the system does as observed from outside (user-facing experience, API contract, error visibility), not how the system achieves it. The pattern is enforced by three converging mechanisms:

1. **Self-host meta-spec** (`openspec-conventions/spec.md`) declares "Behavior-First Specification Boundary" as a normative rule about how OpenSpec specs are to be written.
2. **Per-request `<rules>` injection** — the project's `openspec/config.yaml` ships `rules.specs` containing prose like "Prefer user-facing product behavior and observable outcomes over internal implementation mechanics", which `instruction-loader.ts:262-264` packages into the `rules` JSON field whenever the agent asks for spec instructions.
3. **Grammar enforcement** — the schema mandates `### Requirement: <name>` + `#### Scenario: <name>` with `WHEN`/`THEN` bullets. Because the grammar requires scenarios to be expressed in trigger/outcome form, attempts to write implementation prose collide with the grammar.

The pattern is distinct from Spec Kit's "what not how" abstraction-level rule. Spec Kit treats specs as one rung of an abstraction ladder (specify above plan above tasks). OpenSpec adds an *observability* axis: specs describe what an outside observer (user, integration partner, test) can detect, while design.md captures internal mechanics. A "what" that names a class is a leak; a "how" that names a user-visible error is fine.

## Underlying Theory

OpenSpec's threat model assumes agents (and humans) drift toward implementation when authoring specs because implementation is more concrete and feels more progress-y. Two failure modes follow:

- **Premature commitment** — specs that name `OAuthProvider` lock the design to OAuth before the design phase happens; specs that say "user can sign in with their existing identity provider" leave room for OIDC, SAML, magic links.
- **Untestability** — specs framed in mechanism (e.g., "the system uses bcrypt") cannot fail meaningfully; specs framed in observable behavior (e.g., "passwords are not recoverable from the database snapshot") can.

By requiring behavior-first reasoning, OpenSpec converts the spec into a **contract that is verifiable at the system boundary**, which is also the form that maps cleanly to scenario tests. The verify skill's "Correctness" dimension (`verify-change.ts:74-92`) is built on this assumption: scenarios are searched for in code as tests or feature checks. If specs are written as mechanism, verify cannot run.

The pattern also defends against implementation churn: when the implementation of a behavior changes (bcrypt → argon2), the spec stays valid because it never named the mechanism.

## Mechanism

### Structure
1. Agent writing a spec must distinguish three layers:
   - **Behavior** (spec.md): what an observer sees — user actions, system responses, error messages, contracts.
   - **Architecture** (design.md): how internals are arranged — components, sequencing, library choices.
   - **Steps** (tasks.md): what the implementer does — file edits, dependency installs, test additions.
2. Each requirement is one `### Requirement:` block with one or more `#### Scenario:` children.
3. Each scenario uses bold-keyword bullets: `**WHEN**`, `**THEN**`, `**AND**` (optionally `**GIVEN**`).
4. SHALL/MUST for normative behavior (`schema.yaml:49`); should/may discouraged.

### Enforcement
- **Prompt** — `<rules>.specs` injection: "Prefer user-facing product behavior and observable outcomes over internal implementation mechanics".
- **Schema instruction field** — proposal/specs instructions in `schema.yaml` repeatedly route mechanism into design.md.
- **Grammar** — `parseDeltaSpec` (`requirement-blocks.ts`) and `Validator` (`src/core/validation/validator.ts`) only recognize the `### Requirement:` / `#### Scenario:` form; mechanism-prose without scenarios won't parse as requirements.
- **Self-host pressure** — the OpenSpec project's own `openspec/specs/openspec-conventions/spec.md` is itself written in this style, providing a calibrated example.

### Variations
- **Behavior with mechanism on the contract** — `openspec-conventions/spec.md:241` (Verb–Noun CLI Command Structure) names CLI commands by syntax because the syntax IS the user-facing contract. The rule "include HOW details only when the mechanism is part of the product contract" (config.yaml) accommodates this.
- **Behavior in delta operations** — when spec.md is a delta (`## ADDED`/`## MODIFIED`/`## REMOVED`/`## RENAMED`), each requirement still adheres to behavior-first; only the framing differs.
- **Per-project rule customization** — projects override `rules.specs` in their own `openspec/config.yaml`. The OpenSpec dogfood adds Windows path scenarios and "explicit list lookup, not pattern matching" — domain-specific behavior axes.

## Cross-References

### Relies On Assumptions
- That LLMs can reliably distinguish behavior from mechanism when given examples (the self-host spec acts as a calibration set).
- That scenario-style writing (WHEN/THEN) is concrete enough to constrain agent prose into behavior framing.
- That users will edit specs and challenge implementation leaks during review.

### Protected By Interceptions
- `<rules>.specs` injection on every artifact request acts as an in-context attention director.
- Schema instruction's "Common pitfall: Using MODIFIED with partial content loses detail" is a related interception against mechanical shortcuts.
- The 4-hashtag scenario rule (`schema.yaml:50-51`) protects against scenarios collapsing into bullet lists that hide implementation prose.

### Composes With Patterns
- `open-spec--cognitive--header-as-identifier-reasoning` — header-based requirement identity only works if requirements are named for behavior, not mechanism.
- `open-spec--cognitive--three-dimension-audit-reasoning` — verify's Correctness axis assumes scenarios are testable behaviors.
- `open-spec--organizational--per-request-context-rules-injection` — the delivery channel for the behavior-first rule.

### Instances Across Frameworks
- **Spec Kit**: "what not how" appears in `spec-kit--cognitive--*` entries — abstraction-level guidance. OpenSpec adds the *observability* axis (boundary contract) and enforces grammar (scenario syntax). 
- **BMAD**: PRD authoring has similar instincts but uses persona-driven elicitation; BMAD's PRDs include features and stories, OpenSpec stays at the behavior contract level.
- **Claude Code**: doesn't ship a spec-authoring framework; this pattern is OpenSpec-distinctive among the analyzed set.

### Theory Linkage
Implements **specification-theory** with a strong twist toward `formal-translation` — the spec is a translatable contract, not a discovery dialogue — but with the unusual choice to define formality as **observability boundary** rather than abstraction depth. Connects to **quality-theory** at the `outcome-correct` end: a scenario is "good" if it's verifiable at the system boundary, not if it followed a process.

## Economic Attributes
- **Cost Tier**: medium — behavior-first authoring requires explicitly considering "what is the user-visible effect" rather than emitting implementation-flavored bullets.
- **When to Skip**: when the mechanism IS the contract (CLI surface, file formats, protocol specs); the rule explicitly carves this out.
- **Tradeoff**: more cognitive work per spec in exchange for spec longevity (specs survive implementation changes) and verifiability (scenarios become tests).
