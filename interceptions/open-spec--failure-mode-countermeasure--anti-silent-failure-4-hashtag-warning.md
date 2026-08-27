# Interception: Anti-Silent-Failure via 4-Hashtag CRITICAL Warning

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Silent format degradation — the agent writes scenarios using `###` (3 hashtags) or bullet points instead of `####` (4 hashtags); the parser doesn't error, it simply *fails to extract* the scenarios, and the artifact graph silently records "0 scenarios" for that requirement
- **Delivery Mechanism**: prompt-text (CRITICAL warning in schema instruction) + structural-constraint (parser is deterministic about its grammar)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `schemas/spec-driven/schema.yaml`
- **Lines**: in the `requirements` artifact's instruction block
- **Quote**:
> **CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently.

This phrasing is used in the schema's `instruction:` text, which is composed by `instruction-loader.ts` into the artifact-creation prompt for the requirements artifact.

- **File**: `src/core/artifact-graph/scenario-extractor.ts` (or equivalent parser module)
- **Behavior**: the parser scans for `####` headers under requirement sections and extracts those as scenarios; non-matching content is simply not extracted.

## The Interception

### Trigger
Always-on whenever the agent is creating or editing a `requirements.md` artifact. The instruction is part of the artifact's prompt context (loaded via `openspec instructions <artifact> --json`).

The trigger condition is essentially: "you are about to write a scenario." The interception fires by being present in the prompt at the moment the agent decides on heading depth.

### Redirect
The agent's natural latitude — "use whatever heading depth feels appropriate, e.g., `###` for 'Scenario A'" — is replaced by an explicit format constraint. The redirect is entirely *upstream of the parser*: the prompt tells the agent the parser is brittle here, and the consequence (silent failure) is named explicitly so the agent understands the cost of deviation.

The interception further redirects the agent's mental model of the parser: instead of "the parser will catch my mistakes," the agent learns "the parser silently drops scenarios that don't match." This shift in mental model is the meta-redirect.

### Mechanism
*Prompt-text* using three reinforcing devices:

1. **CRITICAL marker**: visually elevates the rule above sibling rules in the schema instruction.
2. **MUST language**: imperative, not advisory.
3. **Failure-mode naming**: "fail silently" — the agent is told *what* goes wrong, not just that it must comply.
4. **Specificity**: "exactly 4 hashtags" + the negative examples "3 hashtags or bullets" — the rule is concrete enough to be machine-checkable, and concrete enough to prevent the agent from compromising on `#####` (5 hashtags) instead.

The structural-constraint layer is the parser itself: by being deterministic about grammar, it makes the prompt-text rule have teeth. If the parser were lenient, the rule would be cosmetic.

The mechanism is notable for *naming the silent-failure mode* — most format rules in LLM frameworks just say "use this format" without explaining what happens when you don't. By saying "fail silently," OpenSpec engages the agent's risk-modeling rather than just its rule-following.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent writes a requirements.md with scenarios under `### Scenario A` headers. The artifact looks correct to the agent. The verify step runs `openspec status --json` and reports "Requirement R has 0 scenarios" — the user is confused because the file *visibly* contains scenarios.

Worse: the artifact graph records the requirement as having 0 scenarios, which propagates downstream:
- Verify reports the requirement as incomplete.
- Apply doesn't know what scenarios to implement.
- Sync doesn't promote the requirement to main specs because it lacks scenarios.

The original error compounds across the workflow.

### How Common Is This Failure
Headline-format errors are extremely common in LLM markdown output. Models often vary heading depth based on the surrounding context's apparent depth. A model rendering one section that uses `##` for the section title and another section that uses `#` would naturally use different scenario depths in each.

The CRITICAL rule indicates the OpenSpec authors observed enough silent-failure incidents to make this the *single* CRITICAL-marked rule in the schema (most other rules are unmarked or just bold).

### Model Specificity
More likely under models with strong markdown rendering instincts (which adapt heading depth to context) than under models that follow exact-format rules rigidly. GPT-class models particularly tend to "fix" what they perceive as "incorrect" heading depth.

## Layering

### Layer Depth
First-order failure-mode countermeasure for a *parser-grammar-mismatch* failure. The mechanism has a meta-layer: by naming the silent-failure mode, it teaches the agent to *generally* watch for similar parser-grammar mismatches — a transferable mental model.

### Related Interceptions
- `open-spec--behavioral-guardrail--scenarios-must-use-4-hashtags` — the same rule cataloged as a behavioral guardrail (overlapping coverage; this entry emphasizes the failure-mode angle, the other emphasizes the prohibition angle)
- `open-spec--priority-override--cli-json-as-source-of-truth` — verify and other CLI-emitted truth surfaces this failure visibly when status reports "0 scenarios"

### Guards Pattern
Guards the *artifact-graph-completeness* pattern. The artifact graph depends on parsers correctly extracting structured data from markdown; the rule guards the most fragile parser dependency.

### Based On Assumption
- LLMs vary heading depth based on visual context, not parser grammar.
- Silent failures are worse than loud failures because they don't trigger debugging.
- Naming the failure mode in the prompt is more effective than just stating the rule.
- The parser cannot be made fully tolerant (because heading depth is semantically meaningful in markdown).

## Effectiveness

### Evidence of Effectiveness
- The CRITICAL marker indicates this is the rule the authors most worry about.
- The failure-mode naming ("fail silently") is unusual for prompt-text rules and suggests considered design.
- The verify step provides a downstream check that catches violations even when the prompt-text rule is ignored.

### Potential Weaknesses
- Prompt-text rules can still be ignored if the model's RLHF strongly prefers different formatting; the rule depends on the model respecting the instruction.
- The failure is still silent at the *write* step; verify catches it later, but the agent has already written the artifact.
- A more robust countermeasure would be a parser warning (e.g., "this requirement uses `### Scenario X` — did you mean `####`?") that fires at write-time. This is not present.
- The rule is buried in schema instruction; an agent that doesn't consult `openspec instructions requirements --json` won't see it.

### Comparable Approaches
- **Spec Kit**: format rules in templates; less emphasis on silent failure modes.
- **Superpowers**: format rules in skills; some silent failures named.
- **Claude Code**: format rules sometimes named with consequences ("if you skip this, the linter will fail").
- **BMAD**: similar prompt-level format rules.

OpenSpec's pattern of *naming the silent-failure mode* in the prompt is distinctive: most frameworks state the rule without explaining the consequence. This represents a more sophisticated theory of LLM compliance — that LLMs will adhere to format rules better when they understand the failure mode.
