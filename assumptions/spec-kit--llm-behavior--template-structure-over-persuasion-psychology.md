# Assumption: Template Structure Is Sufficient to Constrain LLM Output Without Persuasion Psychology

## Metadata
- **Framework**: spec-kit
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: spec-driven.md
- **Lines**: 165-167
- **Quote**:
> The true power of these commands lies not just in automation, but in how the templates guide LLM behavior toward higher-quality specifications. The templates act as sophisticated prompts that constrain the LLM's output in productive ways.

### Supporting Evidence
- **File**: spec-driven.md, lines 169-178 — "**Preventing Premature Implementation Details**: The feature specification template explicitly instructs: Focus on WHAT users need and WHY / Avoid HOW to implement (no tech stack, APIs, code structure)"
- **File**: spec-driven.md, lines 193-204 — "**Structured Thinking Through Checklists**: The templates include comprehensive checklists that act as 'unit tests' for the specification."
- **File**: spec-driven.md, lines 206-224 — "**Constitutional Compliance Through Gates**: The implementation plan template enforces architectural principles through phase gates."
- **File**: templates/commands/checklist.md, lines 194-209 — The checklist command uses PROHIBITED/REQUIRED patterns to constrain output: extensive lists of what is "ABSOLUTELY PROHIBITED" and what "REQUIRED PATTERNS" look like.
- Absence: No command uses emotional appeals, self-deprecating framing ("you are TERRIBLE at..."), ego-based motivation ("you are an ELITE engineer"), or threat-based compliance that appear in frameworks like Superpowers.

## The Assumption

Spec Kit assumes that structural constraints — templates with defined sections, checklists with pass/fail criteria, phase gates, PROHIBITED/REQUIRED pattern lists — are sufficient to produce high-quality LLM output. The framework does not employ the persuasion psychology techniques found in other frameworks: no emotional appeals, no self-deprecating framing, no ego-based motivation, no threats of consequences, no identity priming. The belief is that clearly structured templates with explicit constraints will channel LLM capability more reliably than psychological manipulation.

## Why This Is an Assumption

Whether structural constraints alone are sufficient, or whether persuasion psychology produces better results, is an empirical question. Superpowers achieves strong results with heavy persuasion psychology ("you are an ELITE software engineer"), and Get-Shit-Done uses sharp compliance language ("HARD RULE: never skip tests"). Spec Kit's approach may work well with highly instruction-following models but could underperform with models that benefit from motivational framing. A framework making a different assumption might combine structural templates with persuasion techniques.

## Implications

This assumption makes Spec Kit's command templates more readable and maintainable — they read like technical documentation rather than motivational speeches. It also makes the framework's intent more transparent: the constraints are visible in the template structure rather than hidden in psychological framing. However, it may mean that agents are more likely to deviate from constraints when operating near the edges of capability (complex specifications, large context usage). The PROHIBITED/REQUIRED patterns in the checklist command are the framework's strongest structural constraint, but they are structural prohibitions rather than psychologically-motivated ones.

## Dependencies and Conflicts

### Depends On
- LLMs reliably follow structural constraints in templates
- Explicit PROHIBITED/REQUIRED lists are as effective as psychological framing
- Template sections with defined headings create sufficient behavioral channels
- Checklists and validation steps catch deviations from structure

### Conflicts With
- superpowers' heavy use of persuasion psychology (self-deprecation, ego-priming, emotional appeals)
- get-shit-done's sharp compliance language ("HARD RULE", "NON-NEGOTIABLE")
- Approaches that combine structure with motivation

### Related Patterns
- Template-as-behavioral-channel pattern
- PROHIBITED/REQUIRED enumeration pattern (explicit examples of wrong and right output)
- Checklist-as-self-review pattern (agent validates own output against criteria)
- Phase gates as structural enforcement

### Related Interceptions
- PROHIBITED list in checklist.md prevents implementation-testing confusion
- Template section headings prevent what/how conflation in specifications
- Constitution check gates prevent architectural deviation

### Theory Linkage
- This is a testable claim about instruction-following vs. compliance psychology. The framework implicitly argues that structural constraints (what) outperform motivational framing (why/who) in producing compliant LLM output.
