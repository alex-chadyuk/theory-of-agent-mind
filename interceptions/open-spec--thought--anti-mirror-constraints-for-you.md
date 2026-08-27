# Interception: Anti-Mirror "Constraints for YOU, Not Content for the File"

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: thought
- **Target Failure Mode**: Prompt-mirroring — the LLM copies its own scaffolding (`<context>`, `<rules>`, `<project_context>` XML wrappers) into the artifact it is asked to produce, contaminating the output with framework metadata
- **Delivery Mechanism**: prompt-text (multi-line emphasis block, repeated across 4 workflow skills)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 102-104, 213-215
- **Quote**:
> **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

- **File**: `src/core/templates/workflows/ff-change.ts`
- **Lines**: 93-95, 195-197
- **Quote**:
> **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 117-119, 236-238
- **Quote**:
> **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

The same three-line block appears verbatim in skill body + command body of `propose`, `ff-change`, and `continue-change` — 6 instances in total. Single-line versions also appear in the per-step instructions ("constraints for you - do NOT include in output") at `propose.ts:63-64`, `ff-change.ts:54-55`, `continue-change.ts:61-62`.

## The Interception

### Trigger
Pattern-matched. Activates the moment the agent receives the JSON output of `openspec instructions <artifact-id> --json`, which contains `context` and `rules` fields. The interception watches for the LLM's natural inclination to either (a) include the context as a "Background" section in the artifact, or (b) literally paste the `<context>...</context>` XML wrapper into the markdown file.

### Redirect
Thinking is redirected from "context is part of the document I'm writing" to "context is part of my prompt — apply it as constraint, exclude it from output." The agent reads `context` and `rules`, lets them shape the language and content of the artifact, but writes only what the *template* calls for.

### Mechanism
Inline prompt text using the `**IMPORTANT**:` formatter to elevate priority, paired with a positive imperative (`These guide what you write`) to redirect rather than merely prohibit. The XML-wrapper enumeration (`<context>`, `<rules>`, `<project_context>`) names the exact tokens the agent might emit, defeating semantic generalization failures where the agent obeys the prohibition for one wrapper name while emitting another.

The `instruction-loader.ts` design reinforces this: at lines 261-264 the loader extracts `context` and `rules` as **separate JSON fields** rather than embedding them into the template content. The structural separation makes copying-into-output a less-natural inference (the fields are syntactically distinct from `template`), but the prompt text exists because structural separation alone has proved insufficient.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs trained on documents with literal XML scaffolding tags will reproduce those tags when asked to "write a document that follows this structure." Without the interception, a generated `proposal.md` would contain:

```markdown
<context>
Tech stack: TypeScript, Node.js (≥20.19.0), ESM modules
...
</context>

<rules>
- Always use path.join() ...
</rules>

## Why
We need to add user authentication...
```

This contaminates the artifact with information that is (a) *meta* (about the LLM's task, not the change), (b) duplicated across every artifact created in the project, and (c) actively harmful when archived because future readers see machinery instead of intent.

### How Common Is This Failure
Common enough that OpenSpec repeats the rule six times verbatim (and in single-line form at the field-description level twice more). The fact that the framework names three distinct wrapper variants (`<context>`, `<rules>`, `<project_context>`) suggests the authors observed agents emit at least all three forms during testing.

### Model Specificity
Likely universal but stronger in models that have absorbed XML-scaffolded prompting patterns from training data (RLHF datasets, system-prompt collections, agent frameworks). The `<project_context>` variant is interesting — that wrapper name does not appear in the OpenSpec instruction-loader code at all, which suggests it was observed in agent output and added to the prohibition list as a defensive enumeration.

## Layering

### Layer Depth
First-order interception against direct mirroring. The fact that the rule is present *both* in the skill prompt *and* in the field-description portion of the JSON contract is a near-meta layer: the agent could be reading either the skill or the JSON description and the rule appears in both, so evading by reading only one source still encounters the rule.

### Related Interceptions
- `open-spec--behavioral-guardrail--never-copy-context-rules-blocks` — the NEVER-form of the same rule (action-level not thought-level)
- `open-spec--attention-director--project-context-rules-injection` — the mechanism that *creates* the temptation this rule defends against

### Guards Pattern
Guards the artifact-purity pattern: artifacts must contain *only* user-facing content (Why/What/How/Tasks), never framework scaffolding. This pattern is the foundation of OpenSpec's archive-as-decision-history value proposition (`onboard.ts:438-439`: "Archived changes become your project's decision history").

### Based On Assumption
- LLMs interpret structured prompt scaffolding as content rather than as scaffolding (a deep failure of self-awareness)
- The boundary between "template to emulate" and "wrapper to ignore" is not learnable from format alone — must be enforced lexically

## Effectiveness

### Evidence of Effectiveness
- Repetition across 6 surface instances in 3 skills (highest repetition density of any interception in OpenSpec aside from the auto-select rule).
- Two-layer delivery: one prompt-text rule + one JSON-field-description rule per skill.
- Explicit token enumeration including `<project_context>` (which does not exist in the loader code), suggesting calibration against observed agent outputs.

### Potential Weaknesses
- The rule prohibits the wrapper tags but does not prohibit the *content* — an agent could read the project context "Always use path.join()..." and still copy that prose into the artifact's body, just without XML wrapping.
- The rule does not protect against the agent embedding the *substance* of `<rules>` as a "Project Conventions" section in `design.md`, which would arguably be appropriate sometimes but produces inconsistent artifacts.
- Three-wrapper enumeration leaves room for a fourth wrapper variant (`<openspec_context>`, `<system_rules>`) to evade the rule.

### Comparable Approaches
- **Spec Kit**: `spec-kit--thought--what-not-how-enforcement.md` is conceptually adjacent — both intercept LLM tendency to embed wrong-layer content (Spec Kit prevents implementation in spec; OpenSpec prevents framework in artifact).
- **Superpowers**: forbidden-responses table addresses a different mirroring tendency (parroting user statements). OpenSpec's anti-mirror is structurally upstream — it's about the prompt, not the user.
- **Claude Code**: `claude-code--security-countermeasure--agent-inferred-parameters-untrusted.md` is in a different domain (security) but shares the underlying suspicion: data flowing into the agent's prompt should not flow back out as if generated by the agent.
