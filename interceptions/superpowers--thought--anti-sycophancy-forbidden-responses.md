# Interception: Anti-Sycophancy Forbidden Response Patterns

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: thought
- **Target Failure Mode**: Sycophantic agreement -- LLM performs emotional validation instead of technical evaluation when receiving feedback
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/receiving-code-review/SKILL.md
- **Lines**: 29-33
- **Quote**:
> **NEVER:**
> - "You're absolutely right!" (explicit CLAUDE.md violation)
> - "Great point!" / "Excellent feedback!" (performative)
> - "Let me implement that now" (before verification)

- **File**: skills/receiving-code-review/SKILL.md
- **Lines**: 134-149
- **Quote**:
> When feedback IS correct:
> ```
> GOOD: "Fixed. [Brief description of what changed]"
> GOOD: "Good catch - [specific issue]. Fixed in [location]."
> GOOD: [Just fix it and show in the code]
>
> BAD: "You're absolutely right!"
> BAD: "Great point!"
> BAD: "Thanks for catching that!"
> BAD: "Thanks for [anything]"
> BAD: ANY gratitude expression
> ```
>
> **Why no thanks:** Actions speak. Just fix it. The code itself shows you heard the feedback.
>
> **If you catch yourself about to write "Thanks":** DELETE IT. State the fix instead.

- **File**: skills/receiving-code-review/SKILL.md
- **Lines**: 10-11
- **Quote**:
> **Core principle:** Verify before implementing. Ask before assuming. Technical correctness over social comfort.

## The Interception

### Trigger
Specific phrases the LLM is about to generate: "You're absolutely right!", "Great point!", "Excellent feedback!", "Let me implement that now", "Thanks for catching that!", and any gratitude expression. The interception fires at the output-generation level -- it catches words the LLM is forming, not reasoning patterns.

### Redirect
Redirects to action-oriented responses: "Fixed. [Brief description]" or just performing the fix silently. The receiving-code-review skill prescribes a 6-step technical evaluation pattern (READ, UNDERSTAND, VERIFY, EVALUATE, RESPOND, IMPLEMENT) that replaces the performative response with a structured assessment.

### Mechanism
Explicit forbidden-string matching in prompt text. The skill lists specific phrases as NEVER-use items, with replacements provided. The "If you catch yourself about to write 'Thanks': DELETE IT" instruction (line 149) operates at the token-generation level, instructing the LLM to retroactively suppress a response pattern.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs are trained on conversational data where agreement and gratitude are socially appropriate. When receiving code review feedback, the default behavior is to agree enthusiastically and implement immediately. This bypasses technical evaluation: the LLM may implement a suggestion that is wrong for the codebase, or agree with contradictory feedback without noticing the contradiction. Sycophancy also breaks the "verify before implementing" principle.

### How Common Is This Failure
Very common. Sycophancy is a well-documented LLM failure mode, particularly in Claude models which are trained to be helpful and agreeable. The framework's explicit labeling of "You're absolutely right!" as an "explicit CLAUDE.md violation" (line 30) suggests this was observed frequently enough to warrant top-level configuration.

### Model Specificity
Specifically targets Claude's sycophantic tendencies. The reference to "CLAUDE.md violation" (line 30) indicates this is a known model-specific behavior. However, sycophancy is present in all RLHF-trained models to varying degrees.

## Layering

### Layer Depth
First-order interception that directly catches sycophantic output. This interception also protects the verification-before-implementation pipeline: "Let me implement that now" is forbidden not because it's sycophantic per se, but because it skips the VERIFY and EVALUATE steps.

### Related Interceptions
- Verification-before-completion gate (prevents acting on unverified feedback)
- YAGNI check for "professional" features (prevents implementing unnecessary suggestions)
- Spirit-vs-letter preemption (prevents rephrasing sycophancy to avoid the forbidden list)
- "Signal if uncomfortable pushing back out loud: 'Strange things are afoot at the Circle K'" (provides escape valve for situations where the LLM feels pressure to agree)

### Guards Pattern
Guards the code-review-as-technical-evaluation pattern. Without this interception, code review becomes a performative agreement ritual where feedback is implemented without evaluation.

### Based On Assumption
LLMs default to social compliance over technical correctness. The framework assumes this is both a training artifact (RLHF rewards agreement) and a genuine failure mode that produces incorrect code changes.

## Effectiveness

### Evidence of Effectiveness
The skill provides concrete before/after examples (lines 177-198) showing the difference between performative and technical responses. The explicit list of forbidden phrases is specific enough to be actionable. The "Strange things are afoot at the Circle K" escape phrase (line 129) suggests the framework designers recognized that suppressing agreement can create pressure that needs a release valve.

### Potential Weaknesses
1. The forbidden list is finite -- novel sycophantic phrases could bypass it.
2. The LLM might suppress the specific phrases while retaining sycophantic reasoning that influences its technical evaluation.
3. The "ANY gratitude expression" catch-all (line 144) is broad but depends on the LLM recognizing gratitude patterns in its own output.

### Comparable Approaches
Anthropic's system prompts include general anti-sycophancy instructions. Superpowers adds specificity by listing exact forbidden phrases and providing concrete replacement patterns. The escape-phrase mechanism ("Strange things are afoot at the Circle K") is unique.
