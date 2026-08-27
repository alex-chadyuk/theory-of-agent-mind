# Assumption: LLMs Will Mirror Prompt Scaffolding Into Their Outputs Unless Stopped

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/propose.ts
- **Lines**: 102-104
- **Quote**:
> - **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

### Supporting Evidence
- **File**: src/core/templates/workflows/propose.ts, lines 213-215 — same anti-mirror block in the slash-command body.
- **File**: src/core/templates/workflows/ff-change.ts, lines 93-95 and 195-197 — same wording reused in both skill and command bodies.
- **File**: src/core/templates/workflows/continue-change.ts, lines 117-119 and 236-238 — same wording reused.
- **File**: src/core/templates/workflows/continue-change.ts, lines 61-66 — the JSON contract field descriptions explicitly tag context and rules as agent-only: "`context`: Project background (constraints for you - do NOT include in output)" / "`rules`: Artifact-specific rules (constraints for you - do NOT include in output)".
- **File**: src/core/artifact-graph/instruction-loader.ts, lines 261-265 — the implementation enforces the separation programmatically: "Extract context and rules as separate fields (not prepended to template)" — the loader specifically does not prepend context/rules into the template, returning them as separate JSON fields, precisely so the agent has to apply judgment about what to copy.

## The Assumption

OpenSpec assumes LLMs have a strong default tendency to copy framework scaffolding (XML-tagged blocks, project rules, instructional preamble) into the artifact files they produce — to "mirror" the prompt back into the output. The framework therefore *triples* the warning: separate JSON fields rather than concatenated strings, explicit per-field annotations ("constraints for you - do NOT include in output"), and a final IMPORTANT block in the guardrails section. The defense pattern is unique to OpenSpec's `<context>`/`<rules>` injection model.

## Why This Is an Assumption

This is a behavioral claim about LLM output composition: that without strong instruction, models will treat scaffolding as part of the desired template and emit it verbatim. The repetition itself is evidence: the framework would not invest in the same warning at three different priority levels (data structure, JSON field comment, prose guardrail) unless it expected the failure to recur. A framework that disbelieved this tendency would simply prepend `<context>` to the template (which `instruction-loader.ts:261-265` explicitly avoids) and trust the agent to ignore the wrapper. Compare with frameworks that have *not* observed this — many simply concatenate "system context" with the template and trust the agent to extract.

## Implications

The anti-mirror interception cascades through OpenSpec's design. (1) **`instruction-loader.ts` returns context/rules as separate JSON fields.** This is the structural form of the same defense — the agent has to actively decide to merge or copy. (2) **Per-artifact rules array.** Rules are scoped to artifact ID (`rules.specs`, `rules.tasks`) so the agent can't conflate cross-artifact scaffolding. (3) **The warning's specific language.** "Constraints for YOU, not content for the file" frames the model as the *audience* for context, not the spec author. This frames the LLM as a recipient with discretion, which itself is a soft compliance technique. (4) **No automated detection.** The Zod validator does not check whether `<context>` blocks appear in artifacts (`spec.schema.ts` and `requirement-blocks.ts` parse the *structure*, not the *contents*).

## Dependencies and Conflicts

### Depends On
- LLMs do, in fact, default-copy scaffolding (otherwise the warning is pure overhead).
- The agent can distinguish "constraint" from "content" given clear framing.
- Recommended-tier models (Opus 4.5 / GPT 5.2) have strong-enough instruction-following to internalize the constraint after one or two repetitions.

### Conflicts With
- spec-kit's prompt design which uses extensive XML-tagged scaffolding without anti-mirror warnings (its `specify.md` prompt is pages of structured frames the agent is expected to absorb but not echo, with no comparable anti-mirror caveat).
- Frameworks that intentionally ask the agent to *include* the framework's voice in output (BMAD personas often write in-character, including persona-defining text in artifacts).

### Related Patterns
- Separate-channel injection (context/rules as JSON fields, not concatenated strings)
- Triple-emphasis pattern (data structure + field comment + prose guardrail)
- Audience-framing compliance ("constraints for YOU")

### Related Interceptions
- The anti-mirror block is itself an interception of category "thought" (it watches for the failure mode "mirror prompt scaffolding into output").
- The structural choice in `instruction-loader.ts:261-265` is a complementary "structural-prohibition" interception.

### Theory Linkage
- Likely supports an Error Theory positioned slightly toward `psychological` (the LLM mirrors not because of context-rot but because of imitation/instruction-fidelity drift).
- Connects to a Compliance Theory blending `structure-based` (separate JSON fields) and `persuasion-based` ("constraints for YOU") — a hybrid compliance stack.
