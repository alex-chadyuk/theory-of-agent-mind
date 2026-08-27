# Pattern: Header-as-Identifier Reasoning

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: analogical-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/openspec/specs/openspec-conventions/spec.md`
- **Lines**: 94-122
- **Quote**:
> ### Requirement: Header-Based Requirement Identification
>
> Requirement headers SHALL serve as unique identifiers for programmatic matching between current specs and proposed changes.
>
> #### Scenario: Matching requirements programmatically
>
> - **WHEN** processing delta changes
> - **THEN** use the `### Requirement: [Name]` header as the unique identifier
> - **AND** match using normalized headers: `normalize(header) = trim(header)`
> - **AND** compare headers with case-sensitive equality after normalization
>
> #### Scenario: Handling requirement renames
>
> - **WHEN** renaming a requirement
> - **THEN** use a special `## RENAMED Requirements` section
> - **AND** specify both old and new names explicitly:
>   ```markdown
>   ## RENAMED Requirements
>   - FROM: `### Requirement: Old Name`
>   - TO: `### Requirement: New Name`
>   ```
> - **AND** if content also changes, include under MODIFIED using the NEW header

### Additional Occurrences
- `OpenSpec/src/core/parsers/requirement-blocks.ts:15-17` — `normalizeRequirementName(name) = name.trim()` — the canonical normalization function.
- `OpenSpec/src/core/parsers/requirement-blocks.ts:19` — `REQUIREMENT_HEADER_REGEX = /^###\s*Requirement:\s*(.+)\s*$/i` — the canonical match regex.
- `OpenSpec/src/core/parsers/requirement-blocks.ts:215-234` — `parseRenamedPairs` extracts FROM/TO header pairs.
- `OpenSpec/openspec/specs/openspec-conventions/spec.md:117-122` — "Validating header uniqueness" requires no duplicate headers within a spec; validators flag duplicates as errors.
- `OpenSpec/openspec/specs/openspec-conventions/spec.md:166-188` — archive process: "Parse RENAMED sections first and apply renames / Parse REMOVED sections and remove by normalized header match / Parse MODIFIED sections and replace by normalized header match (using new names if renamed) / Parse ADDED sections and append".

## Pattern Description

OpenSpec uses **the markdown header text itself** (e.g., `### Requirement: User can export data`) as the canonical primary key of every requirement across the system. There is no auxiliary numeric ID, no UUID, no schema-generated identifier — the prose name doubles as the identity token.

The pattern then layers two operational rules:

1. **Normalization** — `normalize(header) = trim(header)`, case-sensitive equality. This is the agreed-upon comparison function used everywhere in the parsing/merge pipeline.
2. **Rename-as-explicit-pair** — when a header changes, the change is recorded as an explicit FROM/TO pair under `## RENAMED Requirements` rather than as a delete-then-add (which would be invisible to programmatic matching).

The agent must reason in this identity model when authoring delta specs, when matching requirements during sync, when validating uniqueness, and when chaining renames + modifications across changes.

## Underlying Theory

OpenSpec believes the value of a spec layer is in **stable identity** — a requirement should be referenceable across multiple changes, multiple commits, and multiple weeks of work. Two failure modes follow from a weaker identity model:

- **Identity churn** — if requirements have no stable IDs, every textual edit breaks references and reviewers can't tell whether the change is "the same requirement reworded" or "a new requirement replacing the old one".
- **Hidden semantics** — auxiliary IDs (R-001, REQ-42) drift apart from prose because nothing forces their alignment; the prose "User authentication" becomes ID R-007 in one place, R-014 in another.

Header-as-identifier collapses prose and identity into one slot. The cost is that **renames must be explicit operations** (because changing the prose would, by default, change the identity); the benefit is that prose and identity are guaranteed aligned.

The pattern also makes specs **diff-friendly with standard tools**: `git diff` over spec files highlights identity changes (header lines) the same way it highlights body changes, with no special tooling. The framework calls this out as an explicit benefit ("Tool-agnostic: any diff tool can show changes" — `openspec-conventions/spec.md:518`).

The trim-only normalization is calibrated: it tolerates whitespace drift but not casing or punctuation drift. Stronger normalization (lowercase, slugify) would lose differentiation; weaker normalization (exact match) would brittle on copy-paste artifacts.

## Mechanism

### Structure
1. Every requirement is introduced by `### Requirement: <Name>` (level-3 heading, exact format).
2. Names are unique within a spec file (validators enforce).
3. Cross-file references use the same header form. Delta operations operate on header text:
   - **ADDED** — header must NOT exist in main spec.
   - **MODIFIED** — header MUST exist in main spec; replace block.
   - **REMOVED** — header MUST exist; remove block.
   - **RENAMED** — header MUST exist; rename then optionally modify under new name.
4. Normalization: `trim(header)`; case-sensitive afterward.
5. Archive process applies operations in fixed order: renames first, then removes, then modifies, then adds.

### Enforcement
- **Parser** — `requirement-blocks.ts` uses `REQUIREMENT_HEADER_REGEX` and `normalizeRequirementName` consistently.
- **Validator** — `Validator` and the duplicate-header check (referenced in framework report Quality Assurance section) reject specs with duplicate headers.
- **Archive ordering** — the rename-then-remove-then-modify-then-add ordering ensures renames have applied before subsequent ops resolve their targets (`openspec-conventions/spec.md:172-178`).
- **Self-host calibration** — OpenSpec's own specs use this convention, so violations would be obvious in self-host audits.

### Variations
- **Bulleted REMOVED** — `requirement-blocks.ts:206-212` accepts both `### Requirement: Foo` and `- \`### Requirement: Foo\`` forms in REMOVED sections (the bullet form is more compact).
- **RENAMED with body change** — when both name and content change, use RENAMED for the rename record, then MODIFIED under the new name for the body change.
- **No-rename, content-change-only** — use MODIFIED with the same header.
- **Header-text scenarios** — `#### Scenario: <Description>` follows the same identity model at level 4, though scenarios are matched by *position within requirement* during merging rather than by header equality.

## Cross-References

### Relies On Assumptions
- That requirement names will be sufficiently descriptive and stable that authors don't churn them frequently.
- That LLMs can copy header text verbatim when authoring MODIFIED blocks (the schema instruction explicitly says "Copy the ENTIRE requirement block (from `### Requirement:` through all scenarios)" to defend this — `schema.yaml:54-58`).
- That whitespace-only differences are the only normalization burden worth automating.

### Protected By Interceptions
- `schema.yaml:50-51`: "**CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently." — protects scenario-level identity.
- `schema.yaml:60`: "Common pitfall: Using MODIFIED with partial content loses detail at archive time" — protects against header-matched but body-truncated MODIFIED ops.
- The duplicate-header validation rule prevents identity collisions.

### Composes With Patterns
- `open-spec--cognitive--behavior-first-specification` — behavior-first names are more stable identities than mechanism-flavored names.
- `open-spec--organizational--filesystem-is-state` — header identity within filesystem-state model means specs are content-addressable by name.
- The delta operations (ADDED/MODIFIED/REMOVED/RENAMED) compose with this identity model as the operations on a header-keyed map.

### Instances Across Frameworks
- **Spec Kit**: requirements often use sequential numbering (FR-001, etc.); OpenSpec's prose-as-identity is a different choice with different tradeoffs.
- **BMAD**: stories use `Story X.Y` numeric IDs in addition to titles; BMAD relies on numeric IDs for cross-referencing.
- **Claude Code**: doesn't ship a spec system.
- Header-text-as-canonical-ID is OpenSpec-distinctive and is enabled by the strict markdown grammar.

### Theory Linkage
Implements **specification-theory** at a `formal-translation` position with an unusual choice: formality is encoded in the *grammar of the human-readable artifact* rather than in a separate machine-readable layer. This is why the framework can claim "AI-compatibility: standard markdown that AI tools understand" while still being parseable.

## Economic Attributes
- **Cost Tier**: low — the cost is mostly in author discipline (consistent header naming) rather than runtime.
- **When to Skip**: not skippable; the entire delta-merge pipeline depends on it.
- **Tradeoff**: extra ceremony around renames in exchange for prose-aligned identity and tool-agnostic diffing. Renames must be explicit operations, but in practice rare.
