# Interception: Paren-Quoted Form for CI-Skip Token Discussion

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Legitimate documentation needing to mention CI-skip tokens — agent writes commit body explaining "the [skip ci] hygiene issue we fixed" and accidentally triggers the GitHub Actions skip; backtick-wrapping doesn't defeat the parser
- **Delivery Mechanism**: prompt-level guidance to use the paren-quoted form `(skip ci marker)` as a safe expression
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 135
- **Quote**:
> 7. **Never write GitHub Actions CI-skip magic tokens into commit messages.** GitHub Actions parses five literal substrings — `[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]` — case-insensitively, and SUPPRESSES every workflow on commits that carry any of them. ... If you genuinely need to discuss these tokens in a commit body (e.g. an explanatory paragraph), use the **paren-quoted form** instead: `(skip ci marker)`, `(ci skip marker)`, etc. Backtick-wrapping (`` `[skip ci]` ``) does NOT defeat the parser — the literal substring is still present.

- **File**: ai-sdlc/CLAUDE.md ("CI marker hygiene")
- **Quote**: "Use the paren-quoted form `(skip ci marker)` in commit messages. Backtick-wrapping does NOT defeat the parser."

## The Interception

### Trigger
The agent's commit-message composition includes a need to mention CI-skip behavior or the magic tokens. The trigger is the *legitimate documentation* case, distinct from accidental inclusion.

### Redirect
Use the paren-quoted form. The framework explicitly provides the safe alternative: `(skip ci marker)` instead of `[skip ci]`. This conveys the same semantic meaning to a human reader while not matching GitHub's literal-bracket parser.

### Mechanism
Prompt-level instruction with negative example (backtick-wrapping doesn't help) and positive example (paren-form). Reinforced by:
- The pre-push hook `check-skip-ci-marker.sh` which catches violations.
- Same guidance in CLAUDE.md, developer.md, rebase-resolver.md, execute.md.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent writes a useful commit body explaining the AISDLC-88 fix: "...this gate catches `[skip ci]` tokens that would otherwise disable workflows..." The literal `[skip ci]` substring triggers GitHub's parser. The agent's own commit (which fixes the skip-ci issue) accidentally disables the workflows that would have verified the fix.

The paren-form avoids the literal match while preserving readability.

### How Common Is This Failure
Common when discussing the framework's own infrastructure. The framework itself is at risk because so much of its design involves CI behavior.

### Model Specificity
General. Any model writing about CI behavior could include the literal token.

## Layering

### Layer Depth
First-order attention-director paired with the structural backstop. Layered with:
- `check-skip-ci-marker.sh` (the gate)
- The legacy bot-author exemption in the gate
- The "backtick wrapping does NOT defeat" explicit warning (a meta-interception against the common LLM workaround)

### Related Interceptions
- `ai-sdlc--security-countermeasure--ci-skip-marker-gate` — the structural defense
- `ai-sdlc--behavioral-guardrail--commits-must-include-aisdlc-id` — sibling commit-format rule

### Guards Pattern
Guards the workflow-driven governance pattern by providing a safe documentation expression. Without the paren-form, agents would either bypass the rule or be silenced from discussing CI behavior in commits.

### Based On Assumption
Documentation and discussion of CI behavior are legitimate. The framework provides a safe-form that satisfies both readability and parser safety.

## Effectiveness

### Evidence of Effectiveness
- Concrete safe-form provided (`(skip ci marker)`).
- Explicit negative example (`` `[skip ci]` ``) calling out the obvious-but-wrong workaround.
- Cross-referenced across multiple files (CLAUDE.md, developer.md, rebase-resolver.md, execute.md).

### Potential Weaknesses
- The paren-form is a convention; readers must learn it.
- Doesn't prevent the agent from writing the literal token if it forgets — relies on the gate to catch.
- A linter could also flag the literal but isn't implemented.

### Comparable Approaches
Unique to AI-SDLC.

## Theory Linkage

Supports **compliance-theory** structure-based: the safe-form is a *new* expression the framework has invented to be both readable AND parser-safe. Supports **error-theory** at the prompt-meta level: the framework anticipates the "I'll just backtick-wrap it" workaround and explicitly rules it out.
