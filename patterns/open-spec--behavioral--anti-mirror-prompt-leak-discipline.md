# Pattern: Anti-Mirror Prompt-Leak Discipline

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: behavioral
- **Pattern Type**: context-hygiene
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/continue-change.ts`
- **Lines**: 117-119
- **Quote**:
> - **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

### Additional Occurrences
- `OpenSpec/src/core/templates/workflows/continue-change.ts:62-72` — restated within the artifact-creation step: "Apply `context` and `rules` as constraints when writing - but do NOT copy them into the file".
- `OpenSpec/src/core/templates/workflows/propose.ts:71-72` and `propose.ts:102-104` — same rule, repeated in both step body and guardrails.
- `OpenSpec/src/core/templates/workflows/ff-change.ts:62-63` and `ff-change.ts:93-95` — same.
- `OpenSpec/src/core/templates/workflows/apply-change.ts` — apply doesn't repeat the warning verbatim because apply's outputs are code edits, not artifact files; but the related rule "Use contextFiles from CLI output, don't assume specific file names" is the same anti-fabrication discipline applied to a different surface.

## Pattern Description

When the OpenSpec CLI returns instructions for creating an artifact, the JSON response includes three semantically distinct fields:

- **`template`** — the *structure* the agent should produce, like a markdown skeleton. **Goes into the output file.**
- **`context`** — project-level background (from `openspec/config.yaml`), wrapped in `<context>` semantic markers. **Constraint for the agent; NOT for the output file.**
- **`rules`** — artifact-specific rules, wrapped in `<rules>`. **Constraint for the agent; NOT for the output file.**

The pattern is the explicit instruction to **never copy `<context>`/`<rules>`/`<project_context>` blocks into the produced artifact**. The agent's job is to apply them as constraints during reasoning, not to echo them.

The pattern is repeated four times across the workflow files (`continue`, `propose`, `ff`, plus the inline repetition within each), making it one of the most heavily reinforced behavioral rules in the framework.

## Underlying Theory

OpenSpec's threat model includes a specific failure mode: **agents echoing prompt scaffolding into output**. This happens when:

1. The agent treats every input as potentially-output ("if it was given to me, it might be expected back").
2. XML-tagged content (`<context>`, `<rules>`) reads as "structure to preserve" to LLMs that have learned to maintain document structure.
3. Long instructions blur the boundary between "you should write" and "you have been told".

The result is artifact files that contain the project's `<context>` block at the top, or `<rules>` listed inline, polluting the artifact with framework metadata. This is a real LLM failure mode the framework has observed and explicitly defends against.

The defense has three components:

1. **Semantic separation** — the JSON contract explicitly puts `context`/`rules` in different fields from `template`. The agent must distinguish.
2. **Repeated explicit warning** — the rule appears in every relevant workflow's body AND in its guardrails. The repetition is calibrated to prompt-sensitivity (LLMs are more likely to follow rules they've seen multiple times).
3. **Identity framing** — "constraints for YOU, not content for the file" frames the rule as a directive about the agent's role, not just a formatting rule.

The pattern is also part of OpenSpec's broader **separation between input channels**. Read-context-then-implement says "read upstream artifacts as input"; anti-mirror says "don't echo input into output". Together they create a clean information flow: read → reason → write, with no leaks.

## Mechanism

### Structure
1. CLI's `instructions` JSON returns:
   - `template` (string) — structure for output.
   - `context` (string|undefined) — project background.
   - `rules` (string[]|undefined) — artifact-specific rules.
2. Agent reads all three.
3. Agent uses `template` as the structure of the output file.
4. Agent applies `context` as background that informs prose choices.
5. Agent applies `rules` as constraints on prose choices.
6. Agent does NOT include `context` or `rules` text in the output file.

### Enforcement
- **Prompt** — verbatim "**IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file" repeated across continue/propose/ff in both step body and guardrails.
- **Specific anti-patterns named** — "Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact" lists the exact tags the agent might mirror, increasing salience.
- **Identity framing** — "constraints for YOU" emphasizes role separation.
- **Architectural** — the JSON response structure separates concerns by field, so the agent can in principle recognize the distinction even without the prompt warning.

### Variations
- **Continue / propose / ff** — full anti-mirror block.
- **Apply** — different surface (code edits, not artifact files); the analogous rule is "Use contextFiles from CLI output, don't assume specific file names" — anti-fabrication for paths.
- **Verify** — verify produces reports, not artifacts; no anti-mirror needed because the report's audience is the user and verbatim quoting is acceptable.
- **Sync** — sync edits main specs based on delta specs; the related rule is "Preserve existing content not mentioned in delta" — different anti-mirror (don't replace what the delta didn't specify).
- **Explore** — explore doesn't write artifacts by default; the analog is "Don't auto-capture - Offer to save insights, don't just do it".

## Cross-References

### Relies On Assumptions
- That LLMs are prone to echoing tagged input ("structure-preservation bias").
- That repeated rule statement increases compliance (calibrated to prompt-sensitivity).
- That JSON field semantics are reliable channels (the agent can distinguish `template` from `context` because they arrive in different keys).

### Protected By Interceptions
- This rule itself is a thought-interception against the structure-preservation bias.
- "Use contextFiles from CLI output, don't assume specific file names" (apply-change.ts:150) is the path-version anti-fabrication interception.

### Composes With Patterns
- `open-spec--behavioral--read-context-then-implement` — reads context for use, doesn't echo.
- `open-spec--cognitive--cli-mediated-ground-truth` — the JSON contract is the channel.
- `open-spec--organizational--per-request-context-rules-injection` — the injection mechanism whose echo this rule blocks.

### Instances Across Frameworks
- **BMAD**: step-file architecture (`bmad--cognitive--step-file-sequential-reasoning`) doesn't have this issue at the same level — step files are not echoed because they're procedural, not prose. BMAD does have a related "NEVER create mental todo lists from future steps" rule.
- **Spec Kit**: doesn't ship a similar XML-tagged context injection; not directly comparable.
- **Claude Code**: system reminders and skills are similarly invisible to user; the framework relies on system-prompt-vs-user-message distinction. OpenSpec ships in skill content (no system prompt access), so it must enforce via prompt rule.
- **Superpowers**: has analogous discipline around skill metadata (frontmatter) not being echoed.
- The `<context>`/`<rules>`/`<project_context>` triple-target naming is OpenSpec-distinctive — it specifically lists the three tag forms most likely to be mirrored, suggesting empirical observation.

### Theory Linkage
Implements **error-theory** at psychological end — names the structure-preservation bias as the failure mode. Also implements **compliance-theory** with persuasion-based devices (identity framing: "constraints for YOU"). The pattern's heavy repetition is itself a compliance technique calibrated to prompt-sensitivity.

## Economic Attributes
- **Cost Tier**: low — the rule is purely about output filtering, no extra reasoning required.
- **When to Skip**: never; mirroring `<context>`/`<rules>` would corrupt every artifact in the change folder.
- **Tradeoff**: prompt verbosity (the rule is repeated 4+ times) in exchange for output cleanliness.
