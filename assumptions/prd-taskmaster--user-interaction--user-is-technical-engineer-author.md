# Assumption: The User Is a Technical Engineer Capable of Authoring 12-Section PRDs

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 36
- **Quote**:
> - **Engineer-Focused**: Technical depth, code examples, architecture

### Supporting Evidence
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 152-227 — REQ-001 worked example expects the user to engage with TypeScript interfaces, JWT/TOTP standards, bcrypt cost factors, and database SQL DDL.
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 480-518 — sample database schema includes UUIDs, foreign keys, CHECK constraints, indexes — the user is expected to understand or extend this.
- **File**: prd-taskmaster/SKILL.md, Lines 100-104 — Discovery questions 6-9 are explicitly technical: "Existing codebase or greenfield? / Tech stack? / Integration requirements? / Performance/scale requirements?" — assuming the user can answer.
- **File**: prd-taskmaster/reference/taskmaster-integration-guide.md, Lines 130-156 — "Good Acceptance Criteria" examples include "Password must be hashed using bcrypt with cost factor 12" — the canonical "good" example assumes domain-expert vocabulary.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 39-49 — "**Engineer-Focused**: Primary audience is engineering teams. Include technical depth, code examples, architecture considerations, and implementation details."

## The Assumption

PRD-Taskmaster assumes the user is a technical engineer (or at minimum technically-literate product manager) who (a) can answer technical discovery questions about tech stack, performance, and integrations; (b) can read and meaningfully review a 12-section PRD containing TypeScript interfaces, SQL DDL, OAuth flows, and bcrypt cost factors; (c) can correct the LLM's inferred technical defaults; and (d) can make architectural decisions when prompted ("Used taskmaster before? Estimated complexity?"). The framework is not designed for non-technical product managers, designers, or end-users.

## Why This Is an Assumption

This is not the universal user model. Other PRD-generation frameworks target product managers (lighter on code, heavier on UX), founders (heaviest on problem framing, lightest on tech), or end-users (heavy on storytelling). PRD-Taskmaster's worked example puts a TypeScript request/response interface and a `CREATE TABLE user_2fa` block on the page; that is a deliberate choice about who the document is FOR. A framework with the opposite assumption would lead with user-journey diagrams and outcome-shaped narrative, leaving technical specs to a separate doc.

## Implications

- The 13 quality checks (`script.py:cmd_validate_prd`) include "Technical considerations address architecture" (Check 9) and "Requirements numbered REQ-NNN" (Check 8) — pure-engineer hygiene.
- A non-engineer user who answers "I don't know" to the tech-stack question is supposed to fall back on smart defaults, but the resulting PRD still contains engineer-readable spec — there is no "executive PRD" mode.
- Validation gates like "Technical Specification: [Code example, API spec, or detailed technical description]" (template line 165-167) reward technical content; a user incapable of writing it gets a low score.
- The READMEs / FAQ (`README.md:296-311`) explicitly carve out "Maybe not for you if: You prefer minimal documentation" — the framework recognizes its narrowness.
- The CLAUDE.md.template's TDD/branching/tooling guidance assumes the host project has a real engineering workflow.

## Dependencies and Conflicts

### Depends On
- The user is comfortable with code, JSON, SQL, and architecture diagrams.
- The user has the patience for 13 discovery questions about engineering specifics.
- The user can recognize bad LLM-generated tech inferences and correct them.

### Conflicts With
- Non-engineering PRD frameworks (product / UX / strategy).
- Lightweight "lean PRD" frameworks for early-stage exploration.
- End-user-facing requirement-collection tools.

### Related Patterns
- 12-section comprehensive template as `organizational/artifact-cascade` anchor.
- Discovery interview as `cognitive/decomposition` pattern.

### Related Interceptions
- The vague-language regex (script.py:101-105) penalizes prose-shaped requirements ("should be fast"), incentivizing engineering-prose ("< 200ms p95").

### Theory Linkage
- **specification-theory** (formal-translation): the user is treated as a co-author of a formal engineering spec, not as a stakeholder being interviewed.
- **quality-theory** (process-correct): "good PRD" is defined by structural conformance to engineering norms (REQ-NNN, SMART metrics, P0/P1/P2), not by stakeholder satisfaction.
