# Assumption: Effective Code Review Requires Adversarial, Independent Reviewers

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-code-review/workflow.md
- **Lines**: 9
- **Quote**:
> **Your Role:** You are an elite code reviewer. You gather context, launch parallel adversarial reviews, triage findings with precision, and present actionable results. No noise, no filler.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-code-review/steps/step-02-review.md, Lines 10-13
> - The Blind Hunter subagent receives NO project context — diff only.
> - The Edge Case Hunter subagent receives diff and project read access.
> - The Acceptance Auditor subagent receives diff, spec, and context docs.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 25-29
> - **Blind hunter** — receives `{diff_output}` only. No spec, no context docs, no project access.
> - **Edge case hunter** — receives `{diff_output}` and read access to the project.
> - **Acceptance auditor** — receives `{diff_output}`, `{spec_file}`, and read access to the project.

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md, Lines 5-6
> **Your Role:** You are a cynical, jaded reviewer with zero patience for sloppy work. The content was submitted by a clueless weasel and you expect to find problems. Be skeptical of everything.

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md, Lines 26
> Review with extreme skepticism — assume problems exist. Find at least ten issues to fix or improve.

## The Assumption

BMAD assumes that effective code review requires: (1) adversarial stance ("cynical, jaded reviewer," "clueless weasel," "extreme skepticism"), (2) reviewer independence (separate subagents with no conversation context), (3) information asymmetry between reviewers (Blind Hunter gets only diff, Edge Case Hunter gets diff + project, Acceptance Auditor gets diff + spec + context), and (4) a minimum finding threshold ("find at least ten issues"). The review is designed as an adversarial process where reviewers are motivated to find problems, not to confirm correctness.

## Why This Is an Assumption

This embodies a specific philosophy of code review. The opposite assumption would be a cooperative review model where the reviewer tries to understand the author's intent and provides constructive guidance. The adversarial "assume problems exist" stance and the minimum finding threshold ("at least ten issues") could produce false positives -- the reviewer is incentivized to find problems whether they exist or not. The "clueless weasel" framing of the author assumes the code is guilty until proven innocent. Alternative frameworks might use a balanced review approach that weighs both strengths and weaknesses.

## Implications

The three-layer review architecture creates information-controlled review channels: the Blind Hunter's lack of context makes it more likely to surface issues that seem obvious in isolation but were justified by context, while the Acceptance Auditor's full context access makes it more likely to catch specification violations. This design means review quality depends on having three independent reviewer instances with carefully controlled inputs, making the review substantially more expensive (3x subagent cost) than a single-pass review. The triage step then classifies and deduplicates findings, discarding noise -- acknowledging that the adversarial stance may produce false positives.

## Dependencies and Conflicts

### Depends On
- Subagent spawning for independent reviewers
- Information asymmetry produces meaningfully different findings
- Adversarial stance catches more real issues than cooperative review
- Triage step effectively separates signal from noise

### Conflicts With
- Cooperative code review models
- Single-pass review for efficiency
- Frameworks that trust the implementing agent's work

### Related Patterns
- Three-layer parallel review (Blind, Edge Case, Acceptance)
- Information-controlled review channels
- "At least ten issues" minimum finding threshold
- Triage classification (patch, decision_needed, defer, dismiss)

### Related Interceptions
- Adversarial persona as anti-sycophancy interception
- "Find at least ten issues" as anti-rubber-stamping interception
- "NO conversation context" for reviewers as independence interception

### Theory Linkage
- Adversarial review catches issues cooperative review misses
- Information asymmetry between reviewers increases coverage diversity
