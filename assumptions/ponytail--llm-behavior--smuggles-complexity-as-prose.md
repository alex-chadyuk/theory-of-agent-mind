# Assumption: A Constrained LLM Smuggles Complexity Back as Prose Unless Capped

## Metadata
- **Framework**: Ponytail
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-59
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it. No essays, no feature tours, no design notes. If the explanation is longer than the code, delete the explanation, every paragraph defending a simplification is complexity smuggled back in as prose.

### Supporting Evidence
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 21-24 — the v1 finding that drove this rule: "Total tokens: caveman won by ~4% — ponytail wrote minimal code, then long 'skipped on purpose' essays. Prose ate the code savings."
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 28-30 — v2 fix: "Output cap (code + ≤3 short lines, 'if the explanation is longer than the code, delete the explanation')."
- **File**: skills/ponytail-review/SKILL.md, Lines 31-35 — the verbose hedging style (`❌ "...have you considered whether..."`) it replaces with terse tagged findings.

## The Assumption

When you successfully constrain an LLM to write *minimal code*, it does not become minimal overall — it relocates the suppressed complexity into *prose*: long "here's what I skipped and why" essays, feature tours, design notes. The framework assumes that defending a simplification verbally is itself a form of over-building ("complexity smuggled back in as prose") and that the LLM will do this unless the *output* is explicitly capped, not just the code.

## Why This Is an Assumption

This is an empirically-derived behavioral assumption: the v1→v2 benchmark regression measured it (ponytail wrote minimal code but lost on tokens because of explanation essays). The non-obvious insight is that constraining one output channel (code) causes leakage into another (prose) — the model's tendency to elaborate is conserved, not eliminated. A framework that did not believe this would constrain only code size and consider the job done. Ponytail's bet is that the elaboration tendency is *channel-agnostic* and must be capped wherever it surfaces. The carve-out (explanation the user *asked for* "is not debt, give it in full") shows the framework distinguishing unrequested elaboration from requested elaboration.

## Implications

- The output cap ("at most three short lines," "if the explanation is longer than the code, delete the explanation") exists as a distinct rule from the code-minimization ladder.
- Cost/token metrics are treated as a real measure of the framework's success — minimal code with bloated prose is counted as a *failure* (it lost to caveman in v1).
- The framework polices its own justifications: the agent may not rationalize its simplifications at length.
- This generalizes to review skills, which mandate one-line-per-finding terse output rather than hedging paragraphs.

## Dependencies and Conflicts

### Depends On
- The over-building assumption (the elaboration tendency exists in the first place)
- Token cost is a meaningful success metric worth optimizing

### Conflicts With
- A framework valuing thorough explanation/documentation as a deliverable
- The carve-out itself tensions with the cap: requested explanation is exempt

### Related Patterns
- Output-cap pattern
- Terse tagged-finding format in review/audit

### Related Interceptions
- "every paragraph defending a simplification is complexity smuggled back in as prose" is an anti-rationalization interception on the agent's output

### Theory Linkage
- Extends the over-building theory: the failure mode is *elaboration*, which manifests in code OR prose; suppression must cover both channels.
