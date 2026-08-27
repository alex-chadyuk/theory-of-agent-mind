# Pattern: Resource Estimation via 50KB Project Context Cap

## Metadata
- **Framework**: OpenSpec
- **Domain**: cognitive
- **Pattern Type**: resource-estimation
- **Rigidity**: mandatory (config parsing)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/project-config.ts
- **Lines**: 26–31, 45–46
- **Quote**:
>   // Optional: project context (injected into all artifact instructions)
>   // Max size: 50KB (enforced during parsing)
>   context: z
>     .string()
>     .optional()
>     .describe('Project context injected into all artifact instructions'),
> …
> const MAX_CONTEXT_SIZE = 50 * 1024; // 50KB hard limit

### Additional Occurrences
- **File**: src/core/project-config.ts, lines 103–105 — runtime check: context size over cap yields `"Context too large (…KB, limit: 50KB)"` style error
- **File**: src/core/project-config.ts, lines 53–61 — performance note on direct reads; large config still bounded

## Pattern Description

Every project's `openspec/config.yaml` may inject a `context` string into **all** artifact instructions. The framework **caps** that string at **50 KiB**, turning unbounded “dump the wiki into context” into an **explicitly budgeted** band. This is OpenSpec's main **machine-enforced** context-budget knob (distinct from README advice to clear chat context, which is host-level).

## Underlying Theory

Unbounded injected context **dilutes attention** and increases cost per artifact step. A hard cap forces maintainers to **prioritize** what belongs in durable project context vs. what belongs in chat or separate docs.

## Mechanism

### Structure
- Parse YAML → measure `context` byte length → reject/warn beyond `MAX_CONTEXT_SIZE` (per implementation in same file below exports)

### Enforcement
- Zod/schema + runtime check in `readProjectConfig` path

### Variations
- Per-artifact `rules` arrays are separate from the cap (still bounded by overall prompt economics in practice)

## Cross-References

### Relies On Assumptions
- `open-spec--llm-behavior--user-must-defend-against-context-rot.md`
- `open-spec--threat-model--environment-failures-are-operator-owned.md` (related: host still owns chat window)

### Protected By Interceptions
- `open-spec--security-countermeasure--context-size-cap-50kb.md`

### Composes With Patterns
- `open-spec--economic--per-request-context-injection.md`

### Instances Across Frameworks
- BMAD token budgets in step files; Claude Code compaction — different delivery, same scarcity problem

### Theory Linkage
- **Externalization Theory** (move stable context to file, but bound file size)

## Economic Attributes
- **Cost Tier**: medium — prevents runaway per-instruction prepend
- **When to Skip**: no `context` field — zero cost
- **Tradeoff**: Caps expressivity of global project primer vs. predictable token load
