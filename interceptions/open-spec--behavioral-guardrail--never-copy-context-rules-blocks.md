# Interception: NEVER Copy Context/Rules Blocks Into Artifact (Action-Form)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Output contamination — the LLM emits `<context>`, `<rules>`, or `<project_context>` XML wrappers (or their content as named sections) inside artifact files, polluting outputs with framework metadata
- **Delivery Mechanism**: prompt-text (Do NOT directive paired with field-description tags)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 102-104, 213-215
- **Quote**:
> - **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

- **File**: `src/core/templates/workflows/ff-change.ts`
- **Lines**: 93-95, 195-197
- **Quote**: (identical block as above)

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 117-119, 236-238
- **Quote**: (identical block as above)

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 63-64
- **Quote** (per-field tags inside step 4):
> - `context`: Project background (constraints for you - do NOT include in output)
> - `rules`: Artifact-specific rules (constraints for you - do NOT include in output)

## The Interception

### Trigger
Activates whenever the agent has just received the JSON output of `openspec instructions <id> --json` and is about to write the artifact file. The trigger is the moment of *output composition* — when the agent decides what tokens to emit into the file.

This is the action-form of the same rule documented as a thought interception in `open-spec--thought--anti-mirror-constraints-for-you`. The thought form catches the *intention* to copy; this form catches the *act*.

### Redirect
The write action is redirected to skip the wrapper-copying step entirely. The agent reads `context` and `rules`, applies them as constraints during writing, and writes only the template-specified sections.

### Mechanism
Two-tier delivery:
1. *Block-level rule* (lines 102-104 in propose, repeated in ff/continue): three-line emphasis block with `**IMPORTANT**:` formatter, naming the failure category.
2. *Per-field tag* (lines 63-64 in propose, repeated): each time the JSON's `context` and `rules` fields are described, the description itself includes `(constraints for you - do NOT include in output)`. This catches the agent reading the field-description and forming an intent without ever reading the block-level rule.

The two-tier delivery is the mechanism: the rule is delivered both at the procedure level (block) and at the data-structure level (per-field). An agent reading either source encounters the rule.

The classification as *behavioral-guardrail* (vs. the parallel thought entry) reflects the framing: this entry treats the rule as an action-shaping NEVER, where `Do NOT copy ... blocks into the artifact` is an unconditional prohibition on a specific tool invocation pattern (Write a file containing `<context>...`). The companion thought entry treats it as a redirection of intent.

## Failure Mode Analysis

### What Goes Wrong Without This
Generated `proposal.md` files contain:

```markdown
<context>
Tech stack: TypeScript, Node.js (≥20.19.0), ESM modules
Package manager: pnpm
...
</context>

<rules>
- Always use path.join() or path.resolve() for file paths - never hardcode slashes
...
</rules>

## Why
We need to add user authentication for premium features.
```

When archived, this contaminates the project's decision-history. When committed to git, the project repository accumulates duplicated framework metadata (50KB context × N artifacts × M changes) — measurable storage and cognitive cost. When read by humans, the wrapper content distracts from the artifact's actual substance.

### How Common Is This Failure
Frequent. The XML-wrapper convention is heavily represented in agent prompt training data, and LLMs treat `<context>...</context>` as an opening-tag-of-a-block-to-mirror. The framework's choice to (a) repeat the block-level rule across 6 surface instances and (b) reinforce it at the field-description level indicates persistent recurrence.

### Model Specificity
Stronger in models with extensive RLHF on agent-style prompts (the wrapper convention is dominant in such corpora). Possibly weaker in models trained more heavily on free-form text generation, but still present.

## Layering

### Layer Depth
First-order interception against output contamination. Layered with the parallel thought interception (`open-spec--thought--anti-mirror-constraints-for-you`) which targets the *intention*. The structural separation of `context`/`rules` as separate JSON fields (in `instruction-loader.ts:261-264`) is a structural-constraint layer beneath both prompt-level rules.

### Related Interceptions
- `open-spec--thought--anti-mirror-constraints-for-you` — the thought-form companion
- `open-spec--attention-director--project-context-rules-injection` — the mechanism that *creates* the temptation
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader rule that the JSON is constraint, not content

### Guards Pattern
Guards the artifact-purity pattern: artifacts contain only intent, never machinery.

### Based On Assumption
- LLMs cannot reliably distinguish prompt scaffolding from output scaffolding without explicit instruction
- The natural tendency to mirror structure is action-level, not just thought-level — even an agent that "knows" the rule may default to copying when composing tokens
- Per-field tags catch agents who skip the block-level rule

## Effectiveness

### Evidence of Effectiveness
- Six surface instances across 3 skills (propose, ff-change, continue-change) in both skill and command bodies.
- Two-tier delivery: block + per-field.
- Token enumeration `<context>, <rules>, <project_context>` includes one wrapper name (`<project_context>`) that does *not* exist in the loader code, suggesting calibration against observed agent outputs.

### Potential Weaknesses
- The rule prohibits the wrapper tags but not the wrapper *content* — an agent could include the project context as a non-wrapped "Background" section.
- Three-name enumeration leaves room for a fourth wrapper variant.
- No structural enforcement at the write level (the agent's Write tool will accept whatever string).

### Comparable Approaches
- **Spec Kit**: `spec-kit--failure-mode-countermeasure--anti-format-drift.md` — different domain (format compliance) but shares the underlying instinct: catch agent emission of wrong-shape content.
- **BMAD**: workflow files reference templates explicitly; no comparable rule because BMAD doesn't inject context blocks the agent could mirror.
- **Claude Code**: `claude-code--security-countermeasure--agent-inferred-parameters-untrusted.md` — adjacent threat model (untrusted data flowing through the agent).
