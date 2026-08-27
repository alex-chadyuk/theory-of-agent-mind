# Interception: Project `<context>` and Per-Artifact `<rules>` Injection

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: attention-director
- **Target Failure Mode**: Project-aware reasoning failure — the agent writes generic artifacts that ignore project-specific constraints (tech stack, cross-platform requirements, product-language preferences, per-artifact authoring rules) because those constraints live in `openspec/config.yaml` and are not naturally surfaced in the chat
- **Delivery Mechanism**: structural-constraint (instruction-loader injects context/rules into every artifact request) + prompt-text (skills annotate the fields)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/artifact-graph/instruction-loader.ts`
- **Lines**: 202-280
- **Quote**:
> /**
>  * Generates enriched instructions for creating an artifact.
>  *
>  * Instruction injection order:
>  * 1. <context> - Project context from config (if present)
>  * 2. <rules> - Artifact-specific rules from config (if present)
>  * 3. <template> - Schema's template content
>  ...
>  */
> export function generateInstructions(
>   context: ChangeContext,
>   artifactId: string,
>   projectRoot?: string
> ): ArtifactInstructions {
>   ...
>   // Try to read project config for context and rules
>   let projectConfig = null;
>   if (effectiveProjectRoot) {
>     try {
>       projectConfig = readProjectConfig(effectiveProjectRoot);
>     } catch {
>       // If config read fails, continue without config
>     }
>   }
>   ...
>   // Extract context and rules as separate fields (not prepended to template)
>   const configContext = projectConfig?.context?.trim() || undefined;
>   const rulesForArtifact = projectConfig?.rules?.[artifactId];
>   const configRules = rulesForArtifact && rulesForArtifact.length > 0 ? rulesForArtifact : undefined;
>   ...
> }

- **File**: `openspec/config.yaml`
- **Lines**: 3-19
- **Quote** (live example of what gets injected):
> context: |
>   Tech stack: TypeScript, Node.js (≥20.19.0), ESM modules
>   Package manager: pnpm
>   CLI framework: Commander.js
>
>   Product language:
>   - Write OpenSpec proposals and specs in user-facing product behavior language
>   - Requirements should describe the experience, observable behavior, and product contract
>   - Avoid implementation-negative SHALL statements when a positive user outcome can express the same rule
>   - Put internal mechanisms in design.md or tasks.md unless the mechanism is itself part of the user-facing contract
>
>   Cross-platform requirements:
>   - This tool runs on macOS, Linux, AND Windows
>   - Always use path.join() or path.resolve() for file paths - never hardcode slashes
>   - Never assume forward-slash path separators
>   - Tests must use path.join() for expected path values, not hardcoded strings
>   - Consider case sensitivity differences in file systems

- **File**: `openspec/config.yaml`
- **Lines**: 21-37
- **Quote** (live example of per-artifact rules):
> rules:
>   specs:
>     - Include scenarios for Windows path handling when dealing with file paths
>     - Requirements involving paths must specify cross-platform behavior
>     - Prefer user-facing product behavior and observable outcomes over internal implementation mechanics
>     ...
>   tasks:
>     - Add Windows CI verification as a task when changes involve file paths
>     - Include cross-platform testing considerations
>   design:
>     ...

## The Interception

### Trigger
Always-on. Activates whenever `generateInstructions` is called — i.e., whenever an artifact creation is being scaffolded. The injection happens automatically; the agent does not request it.

### Redirect
Agent attention is redirected to *project-specific concerns* that the agent's training prior would not surface. Specifically:
- *Tech stack constraints* (use TypeScript, pnpm, etc.) — shapes language and tooling choices.
- *Cross-platform rules* (no hardcoded slashes) — shapes path-handling choices.
- *Product-language preferences* — shapes spec phrasing.
- *Per-artifact rules* (only-for-specs, only-for-tasks, only-for-design) — shapes content per artifact type.

The redirect ensures every artifact-creation reasoning event begins from a project-aware baseline, even for artifacts whose author (the LLM) has never seen the project's conventions before.

### Mechanism
Multi-layer:
1. *Structural injection*: `instruction-loader.ts:262-264` reads `openspec/config.yaml`, extracts `context` and `rules.<artifactId>`, and emits them as JSON fields. Every `openspec instructions <id> --json` call includes them.
2. *Per-artifact targeting*: `rules` is keyed by artifact ID; only rules relevant to the current artifact are sent. This keeps attention focused.
3. *Prompt annotation*: skill prompts (`propose.ts:63-64`, `continue-change.ts:61-62`, etc.) describe the `context` and `rules` JSON fields with usage notes.
4. *50KB cap on context* (`project-config.ts:45`): prevents context bloat from overwhelming attention.
5. *Validation warnings*: `validateConfigRules` (project-config.ts:173-191) warns on unknown artifact IDs in rules, surfacing typos that would otherwise cause silent rule-omission.

The XML-wrapper tag convention (`<context>`, `<rules>`) is mentioned in the loader comment as the *injection order* (lines 207-209), though the actual implementation extracts them as separate JSON fields rather than embedding them in the template. The wrapper-name convention persists as a documentation/migration artifact and is the source of the anti-mirror interception (`open-spec--thought--anti-mirror-constraints-for-you`).

The dogfood example (`openspec/config.yaml`) demonstrates real usage: cross-platform path handling rules, product-language preferences, per-artifact rules — all things the agent would not infer from the prompt alone.

## Failure Mode Analysis

### What Goes Wrong Without This
Generic artifacts that ignore project specifics. Concrete failures:

1. *Path bugs in tasks*: agent writes "test that file path equals `/Users/x/file.ts`" when the project's cross-platform rule requires `path.join('Users', 'x', 'file.ts')`.
2. *Wrong vocabulary in specs*: agent writes "the system shall implement OAuth2" when the product-language rule prefers "users can authenticate."
3. *Missing per-artifact concerns*: agent writes a tasks.md without a Windows CI verification task, missing the rule for the `tasks` artifact.

The injection forces project awareness at every artifact creation. The dogfood shows how OpenSpec uses this for itself: the framework's own development is shaped by its own context-injection.

### How Common Is This Failure
Project-specific concerns are by definition unknown to the LLM's training. The framework's choice to inject them on every artifact request (rather than relying on system-prompt persistence) reflects the recognition that context degrades across long sessions.

### Model Specificity
Universal. Per-request injection is more reliable than system-prompt-once-per-session, especially for long sessions where session-start instructions can fall out of attention.

## Layering

### Layer Depth
First-order attention director, structurally enforced. Layered with `open-spec--thought--anti-mirror-constraints-for-you` (which prevents the agent from copying the injected content into outputs) and `open-spec--attention-director--instructions-json-before-artifact` (which is the per-artifact attention director that consumes this injection).

### Related Interceptions
- `open-spec--thought--anti-mirror-constraints-for-you` — paired interception preventing output contamination
- `open-spec--behavioral-guardrail--never-copy-context-rules-blocks` — action-form companion
- `open-spec--attention-director--instructions-json-before-artifact` — the consumption pathway
- `open-spec--security-countermeasure--context-size-cap-50kb` — the size limit that protects against bloat

### Guards Pattern
Guards the *project-aware artifact authoring* pattern. The pattern depends on the agent receiving project-specific scaffolding for every artifact; this director is the delivery mechanism.

### Based On Assumption
- Project-specific concerns matter and are knowable
- Per-request injection is more reliable than session-start persistence
- Per-artifact targeting (rules.specs vs. rules.tasks) prevents attention dilution
- 50KB is a workable cap for context (small enough to fit in attention budget; large enough for real project guidance)

## Effectiveness

### Evidence of Effectiveness
- The framework's own `openspec/config.yaml` is the dogfood example — OpenSpec authors use this mechanism on themselves with real cross-platform/product-language rules.
- Per-artifact targeting (rules keyed by artifact ID) is calibrated to attention-budget concerns.
- Validation warnings on unknown artifact IDs catch typos that would silently omit rules.
- The 50KB cap is enforced (project-config.ts:103-110) with a warning rather than a silent truncation.
- The migration guide explicitly contrasts this with the legacy `openspec/project.md`: "actively injected into every OpenSpec planning request" — calibration evidence (the framework moved from passive context to active per-request injection).

### Potential Weaknesses
- The 50KB cap can truncate meaningful context if a project has extensive guidance.
- Per-artifact rules require correct artifact ID keys; typos cause silent omission (the warnings surface this but only at runtime).
- The agent can comply with rules during reasoning but fail to internalize them — there's no enforcement mechanism for actual rule application beyond the prompt-level annotations.
- Context is injected *into the agent's reasoning* but the user has no visibility into whether the agent applied the rules.

### Comparable Approaches
- **Spec Kit**: `spec-kit--attention-director--constitution-loading-in-plan.md` — closely analogous. Both frameworks inject project-level constraints into every relevant agent operation.
- **BMAD**: `bmad--attention-director--mandatory-config-and-context-loading.md` — same instinct, different mechanism.
- **Claude Code**: memory file pre-flight — adjacent.
- **GSD**: planner agent re-loads `gsd.md` config at multiple checkpoints — same per-action injection pattern.
