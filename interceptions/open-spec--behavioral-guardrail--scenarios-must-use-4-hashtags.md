# Interception: Scenarios MUST Use Exactly 4 Hashtags (Format Guardrail with Silent-Failure Warning)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Format degradation that fails silently — the agent uses `### Scenario:` (3 hashtags) or `- Scenario:` (bullets) instead of `#### Scenario:` (4 hashtags) when authoring spec deltas, causing the parser to silently drop the scenario from the structured output without raising an error
- **Delivery Mechanism**: prompt-text (CRITICAL-tagged format imperative inside schema instruction field)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `schemas/spec-driven/schema.yaml`
- **Lines**: 50-52
- **Quote**:
> - Each requirement: `### Requirement: <name>` followed by description
> - Use SHALL/MUST for normative requirements (avoid should/may)
> - Each scenario: `#### Scenario: <name>` with WHEN/THEN format
> - **CRITICAL**: Scenarios MUST use exactly 4 hashtags (`####`). Using 3 hashtags or bullets will fail silently.
> - Every requirement MUST have at least one scenario.

- **File**: `schemas/spec-driven/schema.yaml`
- **Lines**: 60-61 (companion silent-failure warning for MODIFIED)
- **Quote**:
> Common pitfall: Using MODIFIED with partial content loses detail at archive time.
> If adding new concerns without changing existing behavior, use ADDED instead.

## The Interception

### Trigger
Activates whenever the agent is composing a spec delta file (`openspec/changes/<name>/specs/<capability>/spec.md`) and is about to write a scenario header. The trigger is the moment of header-line composition, where the agent must choose between several plausible markdown header levels.

### Redirect
The header-composition decision is redirected from "use whatever level seems appropriate for the markdown hierarchy" to "use exactly four hashtags, no exceptions." The CRITICAL tag and the named consequence (`fail silently`) communicate that this is not a style preference but a parser-contract requirement.

### Mechanism
Multi-pattern delivery:
1. *Format example* (line 50): `Each scenario: \`#### Scenario: <name>\`` — shows the exact target syntax.
2. *CRITICAL-tagged exact-count rule* (line 51): `**CRITICAL**: Scenarios MUST use exactly 4 hashtags`. The exact-count requirement (not "at least," not "approximately") rules out off-by-one variants.
3. *Named consequence* (`fail silently`): tells the agent what happens if it gets this wrong, providing motivation for the rule and explaining why CRITICAL is warranted.
4. *Companion completeness rule* (line 52): `Every requirement MUST have at least one scenario` — a separate MUST that ensures the scenario block is non-empty, complementing the format rule.

The `fail silently` clause is the most distinctive design choice. Most format rules in agent prompts assume the parser will reject malformed input. OpenSpec's parser is lenient (forgives mismatched headers as headings rather than scenarios) — which means errors propagate undetected. The framework must therefore *escalate prompt severity* to compensate for *parser leniency*. CRITICAL + named-consequence is the compensating mechanism.

The structural-constraint companion: `requirement-blocks.ts` (the parser) consumes `#### Scenario:` lines structurally; non-matching lines are simply not detected as scenarios. The format rule is the prompt-side enforcement of a parser-side contract that has no error path.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent writes a delta spec like:

```markdown
## ADDED Requirements

### Requirement: User Authentication
The system SHALL allow users to log in.

### Scenario: Successful login
- WHEN user submits valid credentials
- THEN system creates session
```

The parser sees `### Scenario: Successful login` as another *requirement-level* heading rather than a scenario. The structured spec graph contains a requirement with no scenarios, which:
- Fails the `Every requirement MUST have at least one scenario` rule.
- Causes verify to flag `Requirement not found in implementation` (because the requirement is malformed).
- Causes archive to silently drop the would-be scenario when applying the delta to the main spec.
- Cannot be detected without re-reading the source file character-by-character.

Worse, the agent has no feedback signal: the file was written, the CLI reported success, the user sees a markdown file that *looks* correct. The failure surfaces only at archive time when sync-specs encounters the malformed structure.

### How Common Is This Failure
Frequent. Markdown header levels are a notoriously variable choice for LLMs — `## / ### / ####` decisions often depend on the document structure surrounding the snippet. The CRITICAL tag's presence indicates this was a recurring authoring failure during development.

### Model Specificity
Stronger in models that internalize markdown convention as flexible (most LLMs). Models trained heavily on heterogeneous documentation will treat `###` and `####` as roughly interchangeable, exactly the wrong intuition for OpenSpec's parser contract.

## Layering

### Layer Depth
First-order interception against format-drift. Layered with the structural separation of OpenSpec's parser (which has no error path for wrong-level headers) — the prompt rule compensates for the structural-leniency choice.

### Related Interceptions
- `open-spec--failure-mode-countermeasure--anti-silent-failure-4-hashtag-warning` — the failure-mode framing of the same rule (this entry catalogs the format guardrail; the failure-mode entry catalogs the silent-failure pattern)
- `open-spec--priority-override--cli-json-as-source-of-truth` — broader rule that the CLI emits authoritative content
- `open-spec--thought--anti-fabrication-use-contextfiles` — adjacent format-and-name discipline

### Guards Pattern
Guards the format-as-contract pattern. Spec markdown isn't free-form authoring — it's a parser input with strict structural expectations.

### Based On Assumption
- LLMs treat markdown header levels as interchangeable absent explicit constraint
- The parser is intentionally lenient (failing-on-malformed would block too many legitimate authoring cases)
- Naming the silent-failure consequence makes the rule sticky in the agent's reasoning
- CRITICAL-tagging is calibrated against the actual cost of this failure (data loss at archive)

## Effectiveness

### Evidence of Effectiveness
- The CRITICAL tag is the highest-severity prompt marker in the framework's schema instructions.
- The `fail silently` clause is unusually specific — most format rules don't name the consequence.
- The companion `Every requirement MUST have at least one scenario` rule provides a verify-able invariant that catches violations downstream.
- The MODIFIED partial-content warning (lines 60-61) follows the same pattern (CRITICAL/consequence-naming), suggesting the framework has a template for silent-failure warnings.

### Potential Weaknesses
- The rule depends on the agent reading the `instruction:` field of the spec artifact's schema. Skills inject this via `openspec instructions specs --json`, so the agent must consume the JSON; if the agent shortcuts to the template only, the rule may not be visible.
- Verify can detect missing-scenarios but cannot detect *wrong-level-header* directly without source re-reading.
- Off-by-two errors (`##### Scenario:`) would also fail silently and are not explicitly named.

### Comparable Approaches
- **Spec Kit**: `spec-kit--failure-mode-countermeasure--anti-format-drift.md` — closest analog. Both frameworks treat format compliance as critical-level. Spec Kit's version uses templates with example markers; OpenSpec uses CRITICAL-tagged direct rules + parser-side leniency.
- **BMAD**: workflow.md format is rigid and parser-checked; no comparable rule because the parser would fail loudly.
- **Claude Code**: no comparable rule; Claude Code's outputs are not parsed by structural extractors.
