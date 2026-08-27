# Theory: Compliance Through Schema and JSON Contracts

## Metadata
- **Framework**: OpenSpec (`@fission-ai/openspec` 1.3.1)
- **Theory Type**: compliance-theory
- **Spectrum Position**: Strongly **structure-based** — adherence is engineered via Zod-validated markdown grammar, workflow DAG rules, filesystem existence as completion, and CLI-emitted instruction payloads; persuasion is secondary (“fluid not rigid” is advisory, not the enforcement layer).
- **Date Extracted**: 2026-05-07

## The Theory

OpenSpec engineers LLM compliance by making **violations mechanically visible or operationally costly**: artifacts must match delta-spec headers and scenario structure; skills are scripted to call `openspec status` / `openspec instructions` and obey returned paths and dependency maps; project `<context>` and `<rules>` inject constraints **as separate fields** the model must not paste into outputs. Persona, moral identity, and rhetorical escalation—central elsewhere—are comparatively thin. The framework bets that **contracts beat charisma**: if the agent follows the JSON handoff and validator-disciplined templates, behavior stays inside rails even under shortcut pressure.

## Spectrum Positioning

### The Spectrum
How is rule-following produced?
- `persuasion-based` ←——————→ `structure-based`

### This Framework's Position
OpenSpec is **near the structure pole**. Enforcement concentrates in validator/parser surfaces, schema `instruction:` blocks, mandatory CLI queries, explicit behavioral guardrails for format (e.g., hashtag rules), and migration/cleanup flows that strip legacy triggers—contrasted with frameworks that layer Cialdini-style persuasion or contempt framing across many skills.

### What the Opposite Would Look Like
A persuasion-heavy toolkit would rely on ALL-CAPS escalation, moral duty language, persona persistence, and narrative identity (“you are the kind of agent who…”) with **minimal** machine validation—compliance would track rhetorical intensity more than parser outcomes.

## Evidence

### Assumptions Explained
- [assumptions/open-spec--agent-capability--agents-can-run-cli-and-parse-json.md](../assumptions/open-spec--agent-capability--agents-can-run-cli-and-parse-json.md) — Compliance assumes routable shell/JSON ritual.
- [assumptions/open-spec--development-workflow--rfc-2119-keywords-disciplined-spec-language.md](../assumptions/open-spec--development-workflow--rfc-2119-keywords-disciplined-spec-language.md) — Normative vocabulary as **linguistic schema**.
- [assumptions/open-spec--llm-behavior--anti-mirror-context-rules-are-not-content.md](../assumptions/open-spec--llm-behavior--anti-mirror-context-rules-are-not-content.md) — Structural separation of constraint vs artifact body.

### Patterns Explained
- [patterns/open-spec--behavioral--anti-mirror-prompt-leak-discipline.md](../patterns/open-spec--behavioral--anti-mirror-prompt-leak-discipline.md) — Mechanical anti-echo discipline tied to instruction loading.
- [patterns/open-spec--economic--asymmetric-rigor-schema-over-process.md](../patterns/open-spec--economic--asymmetric-rigor-schema-over-process.md) — Investment asymmetry: schema/format rigor > phase rigor.
- [patterns/open-spec--organizational--pipeline-dag-topological-order.md](../patterns/open-spec--organizational--pipeline-dag-topological-order.md) — Topological constraints as behavioral scheduler.

### Interceptions Explained
- [interceptions/open-spec--priority-override--cli-json-as-source-of-truth.md](../interceptions/open-spec--priority-override--cli-json-as-source-of-truth.md) — Overrides free-form improvisation with emitted facts.
- [interceptions/open-spec--behavioral-guardrail--never-copy-context-rules-blocks.md](../interceptions/open-spec--behavioral-guardrail--never-copy-context-rules-blocks.md) — Hard guardrail on prompt leakage class mistakes.
- [interceptions/open-spec--behavioral-guardrail--scenarios-must-use-4-hashtags.md](../interceptions/open-spec--behavioral-guardrail--scenarios-must-use-4-hashtags.md) — Mechanical format compliance hook.

## Explanatory Power

### What This Theory Predicts
More future features should extend **validators, merge contracts, and CLI fields** before expanding motivational prose. Teams adopting OpenSpec should observe compliance failures clustering around **parse/schema mismatches** and **JSON skipping**, not around weak prompting tone.

### Predictions Confirmed
Dual emphasis on Zod/custom validation and instruction JSON; repeated “constraints for YOU” pattern; profile/install machinery as structural footprint control.

### Predictions Not Yet Tested
A/B-style evidence is absent in-repo: whether **validator-first** compliance yields higher adherence than **persuasion-heavy** prompts **holding constant** artifact complexity—no controlled study cited in the KB.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| OpenSpec | Strongly structure-based | Zod + CLI JSON contract + delta markdown grammar |
| [BMAD-METHOD](../frameworks/bmad.md) | Layered persuasion + structure | Moral framing and persona **plus** step-files/frozen tags |
| [Superpowers](../frameworks/superpowers.md) | Strongly persuasion-based | Parahuman persuasion patterns and commitment devices in skills |
| [Spec Kit](../frameworks/spec-kit.md) | Moderately structure-based | Templates, caps, hooks—less CLI JSON orchestration than OpenSpec |

## Interactions With Other Theories

- **Error**: Structure-based compliance implements the architectural error theory—ground truth from CLI reduces fabricated state.
- **Quality**: Mechanical validity can be **high while outcome verification stays soft** (verify warns)—schema compliance ≠ product correctness.
- **Specification**: Formal delta instructions **are** the compliance curriculum for translating intent.
- **Autonomy**: Structural contracts define safe autonomy bands (what files exist, what’s ready)—selection prompts add human gates without rhetorical moralizing.
- **Novelty**: Profiles change installed enforcement surface area but preserve the same compliance philosophy.
- **Externalization**: Compliance artifacts live **outside** the chat window—files and CLI responses are the enforcement substrate.
