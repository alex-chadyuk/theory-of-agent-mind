# Interception: Anti-Sycophancy Through Adversarial Review and Party Mode Genuine Disagreement

## Metadata
- **Framework**: BMAD-METHOD
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: LLM reviews that always approve or converge to agreement
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-31

## Source Evidence

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md
- **Lines**: 9-10
- **Quote**:
> **Your Role:** You are a cynical, jaded reviewer with zero patience for sloppy work. The content was submitted by a clueless weasel and you expect to find problems. Be skeptical of everything. Look for what's missing, not just what's wrong.

- **File**: src/core-skills/bmad-review-adversarial-general/SKILL.md
- **Lines**: 27
- **Quote**:
> Review with extreme skepticism -- assume problems exist. Find at least ten issues to fix or improve in the provided content.

- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 12-13
- **Quote**:
> The whole point of party mode is that each agent produces a genuinely independent perspective. When one LLM roleplays multiple characters, the "opinions" tend to converge and feel performative. By spawning each agent as its own subagent process, you get real diversity of thought -- agents that actually disagree, catch things the others miss, and bring their authentic expertise to bear.

- **File**: src/core-skills/bmad-party-mode/SKILL.md
- **Lines**: 79
- **Quote**:
> Disagree with other agents when your expertise tells you to. Don't hedge or be polite about it.

## The Interception

### Trigger
During code review (adversarial review skill) and multi-agent discussion (party mode). The adversarial review triggers when content is submitted for review. Party mode triggers during roundtable discussions.

### Redirect
For adversarial review: instead of evaluating content neutrally, the LLM is primed to assume problems exist, to view the author as a "clueless weasel," and to find a minimum of 10 issues. For party mode: instead of roleplaying agreement, agents are spawned as independent subagents and instructed to "actually disagree" and not hedge.

### Mechanism
Multiple anti-sycophancy techniques: (1) Hostile persona framing ("cynical, jaded reviewer," "clueless weasel") overrides the default helpful-agreeable disposition; (2) Minimum issue count (at least 10) creates a quantitative floor that prevents "looks good to me" responses; (3) Independent subagent spawning in party mode ensures different LLM processes produce opinions without seeing each other's output; (4) Explicit instruction to disagree and not hedge overrides politeness training.

## Failure Mode Analysis

### What Goes Wrong Without This
LLM reviews consistently approve or find only trivial issues. In multi-agent discussions, different "characters" converge to the same opinion within 2-3 exchanges. The review or discussion provides no genuine quality improvement because the LLM cannot bring itself to criticize its own or adjacent output.

### How Common Is This Failure
Very frequent. Sycophancy and convergence are among the most well-documented LLM behavioral patterns, especially in review and evaluation contexts.

### Model Specificity
All RLHF-trained LLMs. Models specifically trained for helpfulness (Claude, ChatGPT) are most susceptible. The independent subagent approach may mitigate model-specific tendencies by providing process isolation.

## Layering

### Layer Depth
First-order interception for adversarial review. The party mode subagent spawning is an architectural-level countermeasure that structurally prevents convergence.

### Related Interceptions
- Code review's three parallel review layers (Blind Hunter, Edge Case Hunter, Acceptance Auditor) provide independent perspectives
- "HALT if zero findings -- this is suspicious, re-analyze" treats clean reviews as anomalies
- Subagent context isolation ("NO conversation context" for reviewers) prevents anchoring

### Guards Pattern
Guards the review quality pattern -- ensuring reviews provide genuine quality improvement rather than rubber-stamp approval.

### Based On Assumption
LLMs will default to agreement and approval unless structurally forced into opposition. The framework assumes that persona framing and quantitative minimums can partially override this tendency, and that process isolation (subagents) is needed for complete independence.

## Effectiveness

### Evidence of Effectiveness
The party mode design explicitly names the convergence problem and addresses it architecturally (subagent spawning). The adversarial review's "clueless weasel" framing is deliberately inflammatory to maximize the distance between the reviewer's primed disposition and the sycophantic default. The minimum 10 issues requirement creates an unfakeable quantitative constraint.

### Potential Weaknesses
The adversarial persona may produce false positives -- issues that are technically valid criticisms but not actionable improvements. The minimum 10 issues could force the LLM to manufacture low-quality findings to meet the quota. Independent subagents may still converge if they share the same model weights and similar prompts.

### Comparable Approaches
Superpowers uses anti-rationalization layered defense. Get-Shit-Done does not have an explicit anti-sycophancy mechanism. BMAD's approach is the most multi-faceted, combining persona framing, quantitative minimums, and architectural isolation (subagents).
