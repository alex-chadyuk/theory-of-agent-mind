# Assumption: Agents Can Derive Useful Kebab-Case Identifiers from Free-Form Descriptions

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/propose.ts
- **Lines**: 30-35
- **Quote**:
> Use the **AskUserQuestion tool** (open-ended, no preset options) to ask:
>    > "What change do you want to work on? Describe what you want to build or fix."
>
>    From their description, derive a kebab-case name (e.g., "add user authentication" → `add-user-auth`).
>
>    **IMPORTANT**: Do NOT proceed without understanding what the user wants to build.

### Supporting Evidence
- **File**: src/core/templates/workflows/ff-change.ts, lines 22-26 — same instruction reused verbatim.
- **File**: src/core/templates/workflows/new-change.ts, lines 21-26 — same instruction.
- **File**: src/core/templates/workflows/onboard.ts, lines 184-187 — onboarding's Phase 4: "DO: Create the change with a derived kebab-case name: `openspec new change "<derived-name>"`".
- **File**: schemas/spec-driven/schema.yaml, lines 16-18 — capability naming reuses the same expectation: "Use kebab-case names (e.g., `user-auth`, `data-export`)" plus "Modified Capabilities: List existing capabilities ... Each needs a delta spec file. Check `openspec/specs/` for existing spec names." The agent is also expected to pick consistent names across specs and tasks.
- **File**: src/core/templates/workflows/new-change.ts, lines 73 and 147 — guardrail: "If the name is invalid (not kebab-case), ask for a valid name", showing the framework expects mostly-correct derivations and only escalates if the result is malformed.

## The Assumption

OpenSpec assumes agents can take an arbitrary free-form description ("add user authentication", "the auth system is a mess", "add real-time collaboration") and reliably emit a short, descriptive, kebab-case slug that (a) is valid as a directory name on macOS/Linux/Windows, (b) is human-recognizable later, (c) does not collide with existing change folders, and (d) for spec capabilities, follows verb-noun conventions and matches the existing `openspec/specs/` naming when modifying. The framework offers minimal fallback (only "if invalid, ask the user").

## Why This Is an Assumption

A framework that disbelieved this capability would either: (a) require the user to type the slug themselves (legacy `openspec/AGENTS.md` workflow leaned this way), (b) generate slugs deterministically from the description via the CLI (no `openspec slug "free text"` command exists), or (c) gate slug emission on a validator round-trip. OpenSpec instead treats slug derivation as a small but real LLM task and trusts model-quality to handle it. The README explicitly recommends Opus 4.5 / GPT 5.2 in part because lower-tier models tend to over-stuff slugs ("add-user-authentication-system-with-oauth-and-jwt").

## Implications

This shifts a small but real cognitive load to the agent and makes the resulting change-folder names model-quality-dependent. Across-session continuity benefits: when the user later says "continue the auth thing", continue/apply skills can do fuzzy matching against the slug. But it also creates a soft naming-collision risk (two agents in two sessions might independently coin `add-auth` and `add-auth-system` for the same task) and a discoverability risk for `bulk-archive` and `sync` skills that need to detect the same capability across delta specs from different changes. The "Modified Capabilities" rule in the proposal schema (`Check openspec/specs/ for existing spec names`) is the only check against drift.

## Dependencies and Conflicts

### Depends On
- The agent can introspect existing `openspec/specs/` and `openspec/changes/` to avoid collisions (assumes filesystem read access).
- The host model's tokenizer behaves consistently enough to produce stable slugs across runs.
- Capability names follow verb-noun pattern by social convention rather than enforcement (the validator does not check this).

### Conflicts With
- BMAD's exhaustive-enumeration pattern, where slugs are pre-defined per persona/skill rather than coined per task.
- Frameworks that require human-supplied identifiers as a defense against LLM hallucination of names that don't match git branches or PR titles.

### Related Patterns
- "Derive identifier from free text" pattern (also used in `openspec-conventions/spec.md` for capability naming)
- Soft-validation pattern (only blocks if invalid, doesn't second-guess valid-looking slugs)

### Related Interceptions
- "If the name is invalid (not kebab-case), ask for a valid name" (new-change.ts:73) — format validation backstop.
- "If a change with that name already exists, suggest using `/opsx:continue` instead" (new-change.ts:148) — collision detection.

### Theory Linkage
- Likely supports a Specification Theory positioned somewhere between `collaborative-discovery` and `formal-translation`: agents must turn human intent into a formal identifier on the first try, but a soft-fail mechanism allows correction.
- Connects to a Quality Theory toward `outcome-correct`: a "good slug" is judged by its later usability, not by following a deterministic naming algorithm.
