# Pattern: Analogical PRD Templating

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: analogical-reasoning
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/reference/taskmaster-integration-guide.md`
- **Lines**: 348–504
- **Quote**:
> ## Common Patterns
>
> ### Pattern 1: CRUD API Feature
> [...]
> Task Breakdown:
> - Create database schema (Small, 2h)
> - Implement create endpoint (Medium, 5h)
> - Add validation middleware (Small, 3h)
> - Write tests (Small, 3h)
>
> Dependencies: None
>
> ### Pattern 2: UI Component Feature
> [...]
> ### Pattern 3: Integration Feature

### Additional Occurrences
- `prd-taskmaster/templates/taskmaster-prd-comprehensive.md` — uses a 2FA worked example throughout 12 sections; the example is itself an analogical scaffold (the user adapts 2FA's structure to their feature).
- `prd-taskmaster/.taskmaster/docs/prd.md` — a 36 KB self-hosted reference PRD ("Agentic Arena-Based Skill Creation"), preserved as a worked exemplar for what comprehensive output looks like in practice.
- `prd-taskmaster/SKILL.md:140` — "Expand examples with project-specific details" — the agent is told to take templated examples and *re-instantiate* them for the user's case.

## Pattern Description

The framework provides **three named PRD shapes** — CRUD API / UI Component / Integration Feature — each with prescribed PRD section content, task-breakdown structure (with size + hour estimates), and dependency graph. These are not generic template fields; they are *worked-out instances* the agent is meant to retrieve when the user's feature *resembles* one of the three.

The agent's reasoning is: classify the user's feature against the three named patterns → pull the corresponding task breakdown structure → re-instantiate it for this feature's specifics. For a CRUD-shaped feature, the agent doesn't reinvent the breakdown ("Create endpoint, Read endpoint, Update endpoint, Delete endpoint, plus tests, plus schema") — it adapts Pattern 1's pre-broken-down structure.

This is reinforced by:
- **Comprehensive template's running 2FA example**: the comprehensive PRD template carries a single worked example (two-factor authentication) through every section. The agent's substitution task is analogical: "do for X what the template does for 2FA."
- **Self-hosted reference PRD**: `.taskmaster/docs/prd.md` is a complete v4.0 PRD for an unrelated project, kept in-tree as a "what good output looks like" anchor.

The 12-section comprehensive template itself is a meta-analogy: the *shape* of a good PRD is fixed, the *content* varies.

## Underlying Theory

The framework's belief is that LLMs generate stronger artifacts when given concrete exemplars than when given abstract slot fillers. Naming three feature archetypes with explicit task breakdowns:

1. Reduces the agent's planning load (don't reinvent what an OAuth flow's task list looks like — Pattern 3 has it).
2. Stabilizes task-count and dependency reasoning (Pattern 3's dependency graph "REQ-002 depends on REQ-001 (auth first); REQ-003 depends on REQ-002" is a memorable schema the agent can transfer).
3. Provides a reasoning-by-analogy fallback when discovery answers are sparse: "this looks like Pattern 1 + a piece of Pattern 3" yields more structured output than "fill in a generic PRD template."

The framework's task-sizing taxonomy (Small 2–4h / Medium 4–8h / Large 8–16h) is *only* well-grounded when applied analogically to one of the three named patterns; for novel feature shapes, the taxonomy degrades to vague guesses. The named patterns absorb that risk.

## Mechanism

### Structure
The three patterns each provide:
1. A skeleton PRD section (Functional Requirements format, REQ-NNN numbered).
2. A task-breakdown table with size labels and hour estimates.
3. A dependency graph between REQs.
4. An expected Taskmaster phase decomposition (e.g. "Phase 1: Create & Read; Phase 2: Update & Delete").

The comprehensive template provides a 12-section running example (2FA) that the agent re-skins per user feature.

The self-hosted reference PRD provides a non-toy completed example (`Agentic Arena-Based Skill Creation` — 36 KB, v4.0).

### Enforcement
- Soft. The integration guide is reference material, not part of the codified `SKILL.md` 12-step flow. The agent must elect to consult `taskmaster-integration-guide.md` when shaping the PRD.
- The validation rubric does not check for analogical fidelity — it checks the PRD structure is intact regardless of which pattern was used.
- The comprehensive template's running 2FA example *implicitly* enforces the analogical mode by being too detailed to ignore — the agent will substitute, not regenerate.

### Variations
- **CRUD pattern** (Pattern 1) — heaviest backend bias; assumes database schema + endpoints + tests.
- **UI Component pattern** (Pattern 2) — props/state/component-file-structure schema; ~28h budget across 8 tasks.
- **Integration pattern** (Pattern 3) — explicit failure-handling REQ ("circuit breaker pattern, retry with exponential backoff") that the other two patterns omit.
- **Comprehensive template (2FA)** — a fourth implicit pattern: security-feature-shaped PRD with bcrypt cost, JWT, encryption-at-rest assumptions baked in.
- **Self-hosted dogfood PRD** — large-system / multi-component reference (not one of the three named patterns; serves as a "comprehensive output exists" proof).

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--analogical-transfer-reliable` (expected): the LLM can transfer a task breakdown from Pattern 1's "CRUD" exemplar to a user's specific resource type.
- `prd-taskmaster--development-workflow--feature-archetypes-cover-most-cases` (expected): most user features fit one of three categories; novel features are rare.
- `prd-taskmaster--development-workflow--task-sizing-taxonomy` (expected): Small/Medium/Large/XL is calibrated against typical web-software work.

### Protected By Interceptions
- Vague-language interception (`script.py:VAGUE_PATTERN`) — catches the case where the agent strips quantification from the analogical exemplar (e.g. "fast endpoint" instead of "<200ms p99").
- "Goals have SMART metrics" check — catches transferred goals that lost their measurement.

### Composes With Patterns
- `prd-taskmaster--cognitive--four-bucket-discovery-decomposition` — Bucket 11 ("Estimated complexity?") is the input that *selects* which named pattern to analogize from.
- `prd-taskmaster--cognitive--resource-estimation-task-count-formula` — the analogical task counts feed `cmd_calc_tasks`'s `requirements * 1.5` formula.
- `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks` — the analogical task structure pre-narrows the cascade.

### Instances Across Frameworks
- **BMAD**: workflow patterns (greenfield-fullstack, brownfield-refactor) are also named feature-archetype templates; PRD-Taskmaster's three patterns are smaller-grained.
- **Spec Kit**: no named feature archetypes; relies on agent generation from `/specify` answers.
- **OpenSpec**: schemas (`spec-driven`, `superpowers-bridge`) are workflow-level templates, not feature-archetype templates.

### Theory Linkage
Serves a **specification-theory** position toward `formal-translation`: rather than co-constructing a spec via dialogue, the agent retrieves a pre-formalized spec shape (CRUD / UI / Integration) and re-instantiates it. Implements **resource-estimation** by pre-computing task counts and hours per archetype, externalizing the hardest-to-calibrate part of estimation onto the named patterns.

## Economic Attributes
- **Cost Tier**: low — analogical re-instantiation is cheap (read template, substitute names) versus generative planning from scratch.
- **When to Skip**: when the user's feature doesn't fit any of the three named patterns; the framework provides no fallback, so the agent must regenerate from the comprehensive template.
- **Tradeoff**: lower variance in PRD output and faster generation, in exchange for solution-shape lock-in (a feature that's neither CRUD-like, UI-like, nor integration-like will still get squeezed into one of these molds).
