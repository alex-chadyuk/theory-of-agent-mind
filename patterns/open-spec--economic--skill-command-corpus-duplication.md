# Pattern: Skill+Command Prompt-Corpus Duplication

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/verify-change.ts
- **Lines**: 9-13 vs 176-184
- **Quote**:
> export function getVerifyChangeSkillTemplate(): SkillTemplate {
>   return {
>     name: 'openspec-verify-change',
>     description: 'Verify implementation matches change artifacts. Use when the user wants to validate that implementation is complete, correct, and coherent before archiving.',
>     instructions: `Verify that an implementation matches the change artifacts (specs, tasks, design).
> ...
> export function getOpsxVerifyCommandTemplate(): CommandTemplate {
>   return {
>     name: 'OPSX: Verify',
>     description: 'Verify implementation matches change artifacts before archiving',
>     category: 'Workflow',
>     tags: ['workflow', 'verify', 'experimental'],
>     content: `Verify that an implementation matches the change artifacts (specs, tasks, design).

### Additional Occurrences
- **All 11 workflow files in `OpenSpec/src/core/templates/workflows/*.ts`** export *both* a `get<Workflow>SkillTemplate()` and a `getOpsx<Workflow>CommandTemplate()`. Each pair contains near-identical 200-500 line bodies.
- **`OpenSpec/src/core/templates/workflows/verify-change.ts`** = 340 lines total, of which roughly 165 lines (the `instructions` body) and 165 lines (the `content` body) are mirrored — only the slash-command lead-in (`/opsx:verify add-auth`) and `description`/`category`/`tags` differ.
- **`OpenSpec/src/core/templates/workflows/archive-change.ts`** = 279 lines: 110-line skill body + 145-line command body, with lines 19-115 vs 132-228 substantively identical.
- **`OpenSpec/src/core/templates/workflows/bulk-archive-change.ts`** = 496 lines: ~240 lines mirrored.
- **Phase 1 framework report** (`knowledge-base/frameworks/open-spec.md` lines 605-606): "Each `*.ts` file exports two functions: `get<Foo>SkillTemplate()` (the SKILL.md `instructions` body) and `getOpsx<Foo>CommandTemplate()` (the slash command body). The two are *near-identical* in most files."
- **`OpenSpec/src/core/shared/skill-generation.ts:56-94`**: `getSkillTemplates()` and `getCommandTemplates()` return parallel arrays — both surfaces are first-class deliverables.
- **`OpenSpec/src/core/global-config.ts:12`**: `Delivery = 'both' | 'skills' | 'commands'`. Default is `'both'` (`global-config.ts:25`) — both forms ship by default.

## Pattern Description

OpenSpec's prompt corpus is **structurally duplicated** across two delivery formats: a SKILL.md (skill) form and a slash-command form. For each of the 11 workflows, the same instructional content is authored twice, with minor differences:

| Difference                      | Skill form                                | Command form                            |
|---------------------------------|-------------------------------------------|-----------------------------------------|
| Front-matter                    | YAML w/ name, description, license, etc.  | YAML w/ name, description, category, tags |
| Lead-in                         | `Verify that an implementation matches…`  | `Verify that an implementation matches…` |
| Argument-passing convention     | Inferred from conversation                 | Inferred OR `/opsx:verify add-auth` style |
| Cross-references                | `Skill openspec-sync-specs`               | `/opsx:sync` slash form                  |

The body — the actual step-by-step instructions, the heuristics, the guardrails, the output formats — is **near-verbatim** between the two. A naive `wc -l src/core/templates/workflows/*.ts` reports ~3,690 lines, but the *unique* prompt content is closer to half that. The framework intentionally pays a 2× authorship and emit cost.

`init.ts` then writes both forms into the user's project: skills to `<tool>/skills/openspec-*/SKILL.md` and commands to per-tool paths (`.claude/commands/opsx/<id>.md`, `.cursor/commands/opsx-<id>.md`, etc.) when `delivery: 'both'`.

## Underlying Theory

OpenSpec ships into 28 host platforms (`src/core/config.ts`), each of which has a different "native" agent invocation surface:

1. **Skills (SKILL.md)** are the canonical Claude Code, Cursor, and OpenCode "skill" abstraction — agent-discoverable through name+description matching (the agent decides when to load the skill based on the user's natural-language ask).
2. **Slash commands** are the canonical user-typed invocation — `/opsx:propose add-auth` directly invokes the command body. Some tools (Codex with `$CODEX_HOME/prompts/`, GitHub Copilot with `.github/prompts/`) have ONLY commands or have skills-but-not-commands (Forge Code, Kimi CLI, Trae).

Shipping only one form would either:
- (a) limit OpenSpec to platforms that support that form (Forge Code has only skills; many platforms lack a `:`-style colon-separated command namespace and use `-` instead), OR
- (b) force users to invoke through the wrong native idiom for their platform.

The duplication is the framework's structural answer to **"work with the tools you already use" without adding a layer of indirection**. The user types whatever feels native to their platform; OpenSpec ships the same instruction in whichever form their platform reads natively.

The cost is paid in three places:
1. **Authorship**: maintainers write each instruction twice; changes must be propagated to both forms (a parity test exists at `OpenSpec/test/core/templates/skill-templates-parity.test.ts:55` to detect drift).
2. **Emit**: `openspec init` writes both forms (when `delivery: 'both'`), doubling the on-disk install footprint.
3. **Maintenance**: bug fixes and instruction updates must touch both forms; the parity-hash test forces this discipline.

## Mechanism

### Structure
```
For each workflow W in ALL_WORKFLOWS (11):
  src/core/templates/workflows/W.ts:
    export function get<W>SkillTemplate(): SkillTemplate
      → returns { name: 'openspec-W', instructions: <body-1> }
    export function getOpsx<W>CommandTemplate(): CommandTemplate
      → returns { name: 'OPSX: <W>', content: <body-2> }
    where body-1 ≈ body-2 (near-verbatim, modulo invocation-style lead-ins)

At openspec init:
  if delivery in ['both', 'skills']:
    for each tool in installed_tools, for each workflow W in profile_workflows:
      write skill to <tool.skillsDir>/skills/openspec-W/SKILL.md
  if delivery in ['both', 'commands']:
    for each tool in installed_tools, for each workflow W in profile_workflows:
      write command to <tool>-specific path via adapters/<tool>.ts.getFilePath(W)
```

### Enforcement
- **Parity tests**: `OpenSpec/test/core/templates/skill-templates-parity.test.ts` includes hash assertions per template (`getFeedbackSkillTemplate: 'd7d83c5f...'`) to catch drift between forms.
- **Tool adapters opt-out of one form**: `forgecode`, `kimi`, `trae` have no command adapter — only skills are emitted for these tools (`AI_TOOLS` in `config.ts`).
- **`delivery: 'commands'` skips skill emission**: users can opt out of one form globally via `openspec config delivery commands`.

### Variations
- **Tools without a colon-separated command namespace** (Cursor, Windsurf, etc.): adapters use hyphen form `opsx-<id>` instead of `opsx:<id>`. The duplication is *with-respect-to-form*, not *with-respect-to-tool* — but each tool still gets at most one of each.
- **Skill+command parity drift**: maintainer-introduced changes must be applied twice; the hash test catches accidental drift but not intentional divergence.
- **Forge Code / Kimi / Trae**: skills-only tools amortize less of the duplication — the skill form is "single-source-of-truth" for them, the command body is unused.

## Cross-References

### Relies On Assumptions
- That host platforms have stable invocation conventions worth shipping to — i.e., users who type `/opsx:propose` won't tolerate "open the skill picker and select openspec-propose" instead
- That maintainers will keep both forms in sync via tooling discipline (parity hash test) rather than via abstraction (e.g., generating one form from the other at build time)
- That the on-disk footprint cost (≤22 files per tool: 11 skills + 11 commands) is acceptable per-project

### Protected By Interceptions
- Parity hash tests in `test/core/templates/skill-templates-parity.test.ts` — structural test that drift will fail CI

### Composes With Patterns
- `open-spec--economic--per-tool-format-shim-investment` (the 27 per-tool adapters are the *other* dimension of the same cross-platform reach investment — adapters multiply the *target* dimension; skill+command duplication multiplies the *source* dimension)
- `open-spec--economic--delivery-mode-tunability` (the `delivery` setting lets users opt out of one form; this entry quantifies the cost users opt out *of*)
- `open-spec--economic--profile-tunable-workflow-set` (workflow filter further reduces the on-disk footprint by skipping unselected workflows)

### Instances Across Frameworks
- **Spec Kit** (28-agent template multiplication): templates are written once per slash command but transpiled per-agent-platform (28 forms). Spec Kit pays a different multiplier — *one-source × N-targets*. OpenSpec pays *two-sources × N-targets*.
- **BMAD** (step-file architecture): each step file is one canonical form. BMAD doesn't ship multiple invocation surfaces for the same content; the step file *is* the prompt.
- **Claude Code** (skills-first): commands and skills can coexist but skill content is the source. No structural duplication to support multiple invocation surfaces.

OpenSpec is unique among the analyzed frameworks in maintaining a structurally near-duplicated source corpus to support both invocation styles within the same target tool.

### Theory Linkage
Embodies OpenSpec's `compliance-theory` position: structure-based discipline (the prompt body is identical regardless of invocation) plus minimal-redirection ergonomics (the user invokes through whatever convention their platform expects). The cost is paid by the maintainer (authorship + parity tests) so that the cost is not paid by the user (no "learn our weird invocation pattern").

## Economic Attributes
- **Cost Tier**: medium — paid mostly in maintainer time (write + sync) and on-disk install footprint (≤22 files per host tool when delivery is `both`). Per-call agent cost is *not* doubled — only one of the two forms is loaded into the LLM context per invocation.
- **When to Skip**: Users can set `delivery: 'skills'` or `delivery: 'commands'` (`global-config.ts:12`) to install only one form. Skipping a form trades convenience-of-native-invocation for halved on-disk footprint and reduced parity-drift risk on user edits.
- **Tradeoff**: Gains native invocation parity across 28 host platforms (users invoke through their platform's idiomatic surface, no learning a new convention), preserves "agent-tool-agnostic" identity, and lets users opt out of either form per-project. Sacrifices maintainer time (every change requires syncing two near-verbatim bodies; parity tests must be maintained), on-disk footprint (~22 files per project at default delivery), and source-of-truth clarity (a maintainer reading a workflow file must know which body is canonical when forms diverge).
