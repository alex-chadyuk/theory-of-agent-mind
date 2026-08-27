# Pattern: Per-Tool Format-Shim Investment (One Source, 27 Targets)

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/command-generation/adapters/claude.ts
- **Lines**: 38-56
- **Quote**:
> export const claudeAdapter: ToolCommandAdapter = {
>   toolId: 'claude',
>
>   getFilePath(commandId: string): string {
>     return path.join('.claude', 'commands', 'opsx', `${commandId}.md`);
>   },
>
>   formatFile(content: CommandContent): string {
>     return `---
> name: ${escapeYamlValue(content.name)}
> description: ${escapeYamlValue(content.description)}
> category: ${escapeYamlValue(content.category)}
> tags: ${formatTagsArray(content.tags)}
> ---
>
> ${content.body}
> `;
>   },
> };

### Additional Occurrences
- **`OpenSpec/src/core/command-generation/adapters/`** contains **27 adapter files**, each implementing the same `ToolCommandAdapter` interface (`getFilePath` + `formatFile`):

| Adapter file       | LoC | Adapter file       | LoC | Adapter file       | LoC |
|--------------------|-----|--------------------|-----|--------------------|-----|
| amazon-q.ts        | 30  | continue.ts        | 32  | junie.ts           | 30  |
| antigravity.ts     | 30  | costrict.ts        | 31  | kilocode.ts        | 27  |
| auggie.ts          | 31  | crush.ts           | 34  | kiro.ts            | 30  |
| bob.ts             | 51  | cursor.ts          | 49  | lingma.ts          | 34  |
| claude.ts          | 56  | factory.ts         | 31  | opencode.ts        | 34  |
| cline.ts           | 31  | gemini.ts          | 30  | pi.ts              | 67  |
| codebuddy.ts       | 32  | github-copilot.ts  | 30  | qoder.ts           | 34  |
| codex.ts           | 44  | iflow.ts           | 33  | qwen.ts            | 30  |
| **median: ~31**    |     | **mean: ~34**      |     | roocode.ts, windsurf.ts | 31, 57 |

- Total adapter LoC: ~920 across 27 files (median 31 LoC, max 67 LoC for `pi.ts`).
- **`OpenSpec/src/core/config.ts`** `AI_TOOLS` registry: 28 entries (3 are skills-only with no adapter: forgecode, kimi, trae).
- **`OpenSpec/src/core/command-generation/registry.ts`** + **`OpenSpec/src/core/command-generation/index.ts`**: registry pattern lookup-by-toolId; one-line addition per new tool.

## Pattern Description

OpenSpec ships **one source** of agent-instruction content (the workflow templates in `src/core/templates/workflows/`) and emits it to **27 different target tools** through a thin adapter layer. Each adapter is approximately **30 lines** and does just two things:

1. **`getFilePath(commandId)`**: returns the per-tool install path. Examples:
   - claude: `.claude/commands/opsx/<id>.md`
   - cursor: `.cursor/commands/opsx-<id>.md`
   - codex: `$CODEX_HOME/prompts/opsx-<id>.md` (env-var resolved, global)
   - gemini: `.gemini/commands/opsx/<id>.toml` (TOML format)
   - kilocode: `.kilocode/workflows/opsx-<id>.md` (workflows/ directory)

2. **`formatFile(content)`**: wraps the canonical command body in the per-tool front-matter format. Variations include YAML (`claude.ts`), TOML (`gemini.ts`, `qwen.ts`), or no front-matter (most others).

The investment shape: **constant per-tool cost (~30 LoC), linear scaling with tool count**. Adding a 28th tool costs one new file and one registry entry; the source-of-truth content is unchanged.

## Underlying Theory

OpenSpec's per-tool adapter pattern reflects three economic principles:

1. **Reach-multiplication is cheap; reach-coupling is expensive.** Writing the workflow content 27 times (once per tool) would cost ~27× the maintenance burden. Writing each adapter to invoke a shared content source costs 27 × 30 LoC ≈ 800 lines, *amortized against unlimited content updates*. The framework chooses one-source-many-targets over per-target rewrites.

2. **The variable axis is *invocation surface*, not *content*.** Every host platform expects the same conceptual instruction ("propose a change with this name"); they differ only in how the instruction is delivered (file path, front-matter format, slash-command vs. skill). The framework isolates this variation in adapters and keeps content uniform.

3. **Maintenance cost scales with *tools*, not *users*.** A new user costs OpenSpec zero LoC. A new tool costs ~30 LoC. The economic profile is "spend on platform breadth, not on per-user features." This is the framework's monetization-of-attention model: by reaching every plausible host platform, OpenSpec maximizes the number of users who can adopt it without changing tools.

The investment is *defensive* against agent-platform fragmentation. As of 1.3.1, the framework supports 28 AI tools — many of which barely existed when 1.0 shipped. The thin-adapter pattern is the architectural answer to "we don't know which tool will dominate next year."

## Mechanism

### Structure
```
src/core/templates/workflows/<W>.ts
  → getOpsx<W>CommandTemplate() returns { name, description, category, tags, body }
       ↓
  src/core/command-generation/index.ts: generateCommands(adapters, contents)
       ↓
  for each adapter in CommandAdapterRegistry:
    for each commandContent:
      filePath = adapter.getFilePath(commandContent.id)
      formatted = adapter.formatFile(commandContent)
      writeFile(projectRoot/filePath, formatted)
```

### Enforcement
- The `ToolCommandAdapter` interface (`src/core/command-generation/types.ts`) is the structural contract — every adapter must implement it.
- The registry (`src/core/command-generation/registry.ts`) validates lookup-by-toolId.
- 3 tools (forgecode, kimi, trae) deliberately have NO adapter — they're skills-only, and `init.ts` skips command emission for them.

### Variations
- **Front-matter format**: most use markdown (e.g., claude.ts), some use TOML (gemini.ts), some have no front-matter (some hyphen-form tools).
- **Path namespace**: most install to project-local `.<tool>/commands/`; codex installs to global `$CODEX_HOME/prompts/`; cline splits skills (`.cline/skills/`) from commands (`.clinerules/workflows/`).
- **Command-name transform**: some tools support colon-style (`opsx:propose`); others require hyphen (`opsx-propose`). Encoded in `src/utils/command-references.ts:transformToHyphenCommands`.
- **`pi.ts` (67 lines, the largest)**: more elaborate front-matter handling — but still fits the same `~30-70 LoC` envelope.

## Cross-References

### Relies On Assumptions
- That a 30-line adapter is sufficient to model any plausible host platform's command convention (true so far across 27 platforms; possibly stretched if a platform invents a non-text instruction format)
- That platform conventions are stable enough to encode (vs. constantly evolving frontmatter requirements that would require rewriting the adapter every release)
- That the user's project structure is project-local + tool-specific directory based (every adapter assumes a `.<tool>/` directory exists or can be created)

### Protected By Interceptions
- None directly — the pattern is structural rather than behavioral. Adapter correctness is verified via integration tests (`OpenSpec/test/commands/` includes per-tool end-to-end tests).

### Composes With Patterns
- `open-spec--economic--skill-command-corpus-duplication` (the per-tool adapter pattern multiplies the *target* dimension; skill+command duplication multiplies the *source* dimension — both are forms of cross-platform reach investment)
- `open-spec--economic--migration-investment-for-legacy-users` (legacy-cleanup also uses the adapter registry to detect+remove pre-OPSX command paths per-tool)
- `open-spec--economic--profile-tunable-workflow-set` (profile selects WHICH workflows; adapters select WHERE they install)

### Instances Across Frameworks
- **Spec Kit** (28-agent template multiplication via `templates/commands/*.md` transpiled through `--ai <agent>`): a similar one-source-many-targets pattern. Spec Kit's templating uses `{SCRIPT}` and `{AGENT_SCRIPT}` placeholders; OpenSpec's uses `getFilePath` + `formatFile` adapter functions. Architecturally analogous; OpenSpec's is more code-driven (TypeScript adapter functions) vs. Spec Kit's more template-driven (placeholder strings).
- **BMAD**: emits per-tool installation packages, with skill packs as the unit of distribution. Closer to bundled per-tool packages than per-tool format shims.
- **Claude Code**: ships *itself* as one tool; the platform IS the target. Inverse problem — Claude Code controls the surface; OpenSpec adapts to many surfaces.
- **Get-Shit-Done**: ships as a Cursor extension primarily. Less per-tool reach.

OpenSpec and Spec Kit are **the two frameworks** in the analyzed set that have meaningfully invested in cross-platform reach as a first-class concern.

### Theory Linkage
Embodies OpenSpec's `compliance-theory` (structure-based across multiple invocation surfaces — every platform sees the same body wrapped in its native idiom) and `agent-capability/platform-capability` assumption (no platform is favored; all are equally adapted). The thin-adapter pattern also reflects an `architectural` rather than `psychological` `error-theory`: format-correctness errors at the file-emit layer are caught structurally (TypeScript types + adapter interface), not via prompt-level interceptions.

## Economic Attributes
- **Cost Tier**: low (per-tool — ~30 LoC each), low-medium (cumulative — ~920 LoC across 27 adapters). Maintenance scales with tool count, not user count.
- **When to Skip**: Tools without an adapter (forgecode, kimi, trae) skip the command emission entirely and use only skills. Per-project, the `delivery: 'skills'` setting bypasses adapters globally.
- **Tradeoff**: Gains 28-tool reach (the framework runs natively on every plausible AI coding platform), per-tool format-correctness (each tool's frontmatter convention is honored), and forward-compatibility (a 29th tool costs ~30 LoC). Sacrifices total LoC overhead (~920 lines of adapter code that is mostly boilerplate), per-tool maintenance burden (every front-matter convention change requires touching one adapter), and abstraction simplicity (the `ToolCommandAdapter` interface must be general enough to serve markdown, YAML, TOML, slash-style, hyphen-style, and global-vs-local install paths).
