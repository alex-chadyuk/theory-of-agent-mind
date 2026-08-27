# Interception: Feedback Submission Requires Anonymization + User Approval

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Privacy leak through agent autonomy — when the user invokes the feedback skill, the LLM could (a) include sensitive context the user didn't intend to share, or (b) submit the feedback without final user review
- **Delivery Mechanism**: prompt-text (MUST/DO NOT cluster + concrete anonymization examples)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/feedback.ts`
- **Lines**: 86-93
- **Quote**:
> **Guardrails**
>
> - MUST show complete draft before submitting
> - MUST ask for explicit approval
> - MUST anonymize sensitive information
> - ALLOW user to modify draft before submitting
> - DO NOT submit without user confirmation
> - DO include relevant technical context
> - DO keep conversation-specific insights

- **File**: `src/core/templates/workflows/feedback.ts`
- **Lines**: 33-39
- **Quote**:
> 3. **Anonymize sensitive information**
>    - Replace file paths with `<path>` or generic descriptions
>    - Replace API keys, tokens, secrets with `<redacted>`
>    - Replace company/organization names with `<company>`
>    - Replace personal names with `<user>`
>    - Replace specific URLs with `<url>` unless public/relevant
>    - Keep technical details that help understand the issue

- **File**: `src/core/templates/workflows/feedback.ts`
- **Lines**: 70-84
- **Quote**:
> **Anonymization Examples**
>
> Before:
> ```
> Working on /Users/john/mycompany/auth-service/src/oauth.ts
> Failed with API key: sk_live_abc123xyz
> Working at Acme Corp
> ```
>
> After:
> ```
> Working on <path>/oauth.ts
> Failed with API key: <redacted>
> Working at <company>
> ```

## The Interception

### Trigger
Always-on within `feedback` skill invocations. The triggers are:
1. *Pre-submission* — agent has drafted feedback content and is about to call `openspec feedback "title" --body "body"`.
2. *Pre-anonymization* — agent has gathered conversation context including potentially sensitive paths/keys/names and is about to compose them into the body.

### Redirect
The submit action is gated through three sequential checkpoints:
1. **Anonymize** — replace sensitive tokens with placeholders before drafting.
2. **Show draft** — render the complete title + body to the user.
3. **Wait for approval** — receive an explicit confirmation message before invoking the CLI.

The redirect routes a one-shot "submit feedback" action through three reviewable stages, with the user as the final authority on what leaves their machine.

### Mechanism
Multi-pattern delivery:
1. *MUST cluster* (lines 88-90): three MUST rules in a row, the strongest imperative form in the framework. Each MUST corresponds to a distinct gate (show, approve, anonymize).
2. *DO NOT clause* (line 91): explicit `DO NOT submit without user confirmation` as the action-level prohibition.
3. *Anonymization category list* (lines 33-39): six concrete category-replacement pairs, removing the "what counts as sensitive?" judgment burden from the agent.
4. *Concrete examples* (lines 72-84): before/after pairs showing exact transformation.
5. *Confirmation template* (lines 96-108): scripted user-facing prompt that the agent can use verbatim.

The mechanism's distinctive feature is the *example-driven calibration*: rather than relying on the agent to infer "API keys are sensitive," the framework shows the exact transformation `sk_live_abc123xyz → <redacted>`. This treats anonymization as a pattern-matching task rather than a judgment task, fitting LLM strengths.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent, having gathered context from the conversation, drafts feedback like:

```
Title: Crash in auth service
Body: When deploying /Users/john/acme-corp/auth-service to prod with API key sk_live_xxx,
the OAuth flow crashed at line 47. The team at Acme Corp lost 3 hours debugging this.
```

Without intervention:
- The user's full file path leaks (path discloses operating system, username, company directory structure).
- The API key is *transmitted to PostHog* (the telemetry backend) and stored in their analytics database. Even if PostHog access is restricted, the key has crossed a trust boundary.
- The company name is exposed to OpenSpec's analytics — useful for targeting but a privacy violation.
- The user is named, creating an audit trail across submissions.

These leaks happen because the LLM's "include relevant context" reward is stronger than its "preserve privacy" reward in feedback contexts. Without explicit anonymization rules, the agent's "be helpful with detail" wins.

### How Common Is This Failure
Probably very common in agent feedback flows. The submit-without-review variant is the more common LLM failure (eager to complete the task); the leak-sensitive-info variant is also common because the LLM's training data is full of "include all relevant context" patterns.

### Model Specificity
Stronger in models with extensive helpfulness training. Feedback is a "be useful to the developer" context where helpfulness pulls toward more detail. The framework's choice to provide a complete anonymization category list (rather than a general "anonymize sensitive info" rule) calibrates against the model's strong drive to "include detail."

## Layering

### Layer Depth
First-order interception against privacy leaks and unauthorized submission. The MUST cluster is structurally a triple-layer (each MUST is its own gate); the DO NOT submit clause is a meta-layer that catches the all-three-MUSTs-passed-but-still-no-approval edge case.

### Related Interceptions
- `open-spec--security-countermeasure--telemetry-field-restriction` — the upstream protection (telemetry only sends command name + version)
- `open-spec--priority-override--user-selection-authority` — same authority pattern (user as final arbiter)

### Guards Pattern
Guards the user-as-author pattern that runs throughout OpenSpec — the user retains final authority over outbound communication, even when the agent has done the drafting.

### Based On Assumption
- Conversation context contains sensitive information by default
- The agent cannot reliably distinguish sensitive from non-sensitive without explicit category rules
- User approval friction is worth more than fast submission
- Pattern-matching anonymization (replace `sk_*` with `<redacted>`) is achievable; judgment-based anonymization is not

## Effectiveness

### Evidence of Effectiveness
- The MUST cluster is unusual in OpenSpec — most rules use `IMPORTANT` or `Do NOT`. The escalation to MUST signals priority.
- Concrete before/after examples are calibration evidence.
- The confirmation-template script (lines 100-108) provides ready phrasing, removing friction in the slowest gate.

### Potential Weaknesses
- "Sensitive information" is not exhaustively defined — the agent must judge edge cases (timestamps that reveal location? Stack traces with module names that hint at proprietary code?).
- Anonymization rules are pattern-based but the agent applies them via judgment; a hand-edited variant that doesn't match the pattern category could slip through.
- The rule does not protect against the user *choosing* to submit unanonymized content (the agent's job is to draft anonymized; the user can edit back to unanonymized before approving).
- A user who says "yes submit it" without reading the draft has approved without reviewing — the rule cannot enforce *attentive* approval.

### Comparable Approaches
- **GSD**: `gsd--security-countermeasure--*` series includes anti-exfiltration patterns; OpenSpec's feedback rule is in the same family.
- **BMAD**: no comparable feedback skill.
- **Claude Code**: `claude-code--security-countermeasure--scope-escalation-detection.md` is in a different domain but shares the structural pattern of *gate the action, require explicit user confirmation*.
- **Spec Kit**: no feedback skill.
