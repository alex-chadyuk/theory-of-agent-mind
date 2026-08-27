# Interception: "My Role Ends At Commit" Self-Indictment

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Premature scope termination — the developer subagent treats the implementation arc (plan → code → verify → commit) as the whole task and hands off rebase/push/PR to "the orchestrator", leaving an unreachable artifact in a worktree
- **Delivery Mechanism**: prompt-text (developer.md, quoted self-indictment + before/after exemplars)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 36, 95-103
- **Quote**:
> If you find yourself thinking "my role ends at commit, the orchestrator handles push + PR" — that thought is **wrong** and is the exact failure mode this prompt was rewritten to eliminate. Rebase the branch. Push the branch. Open the PR **as a draft** (`--draft`). Capture the URL.
>
> ### WRONG behavior — commit landed but no push (do NOT repeat — observed in AISDLC-160, 161, 162)
> ```
> ... return JSON with commitSha set, prUrl: null
> ... notes: "commit landed on the feature branch; orchestrator handles push + PR"
> ```

## The Interception

### Trigger
A specific reasoning step inside the developer subagent's planning: "the orchestrator handles push + PR, so my work ends at the commit step." The trigger is named verbatim so the model can pattern-match against its own forming thought, not just its emitted action.

### Redirect
Three imperative actions in sequence (rebase, push, open draft PR, capture URL) and a re-read of the "Definition of Done" section at the top of the prompt. The redirect also names the cost: a stranded commit = wasted operator time, an unreachable artifact.

### Mechanism
Inline prompt text inside `developer.md`. The interception is paired with three exemplar blocks (CORRECT, CORRECT with mechanical conflict, WRONG — skip rebase, WRONG — no push) so the LLM has a contrastive template. AISDLC-160 / 161 / 162 are cited as the production incidents that surfaced the failure mode — provenance attaches the rule to observed failures.

## Failure Mode Analysis

### What Goes Wrong Without This
The developer commits cleanly, returns `prUrl: null` with a note like "orchestrator handles push + PR." The orchestrator parses the envelope, treats the run as a hard failure (per the explicit `prUrl: null = failed run` rule), and the commit sits in the worktree until someone manually pushes or the worktree is cleaned up. Operator burns time chasing what looks like a successful run but produced no reviewable artifact.

### How Common Is This Failure
Observed three times across consecutive task IDs (AISDLC-160, 161, 162) before this counter-prompt was added. The triple recurrence suggests the failure is the *default* LLM behaviour when given a multi-stage task with one stage feeling like a "natural" stopping point.

### Model Specificity
The framework's models are `model: inherit` — no model is hardcoded. The interception language (second-person address, "that thought is wrong") suggests the framework treats this as a general LLM scope-termination tendency rather than a model-specific quirk.

## Layering

### Layer Depth
First-order interception on a named thought pattern. Layered with: (a) the JSON envelope's `prUrl: null = failed run` contract (validate-agent-output rejects), (b) the CORRECT/WRONG exemplar blocks, (c) the "Definition of Done — read this FIRST and last" framing at the top of the prompt. The thought interception is the cognitive surface; the JSON contract is the structural backstop.

### Related Interceptions
- `ai-sdlc--failure-mode-countermeasure--json-envelope-contract` — structural backstop that rejects the wrong return shape
- `ai-sdlc--attention-director--definition-of-done-bookending` — the "read this FIRST and last" attentional framing
- `ai-sdlc--behavioral-guardrail--rebase-before-push-mandate` — the rebase-before-push hard rule the same prompt enforces

### Guards Pattern
Guards the rebase-before-push pattern and the open-draft-PR pattern; both are part of `commit-discipline` and `incremental-delivery`.

### Based On Assumption
LLMs decompose multi-stage tasks at "natural" cognitive joints (commit feels like an ending), and will silently truncate scope at the joint unless the joint is explicitly named as inside-scope. Also: the LLM is more likely to comply when shown the exact wrong-thought verbatim than when given a generic "complete all steps" instruction.

## Effectiveness

### Evidence of Effectiveness
- Explicit observed-failure provenance: AISDLC-160, 161, 162 cited inline.
- The CORRECT exemplars include the literal `[ai-sdlc-progress]` log lines the agent emits, giving a checkable trace.
- The JSON contract structurally enforces what the prompt asks for — if the thought interception fails, the structural one catches the missing `prUrl`.

### Potential Weaknesses
- The redirect is verbal, not structural — a determined "I'll skip this because it failed once" rationalisation can still bypass the prompt text. The structural backstop catches the artefact but not the wasted run.
- "Open as draft" is part of the redirect; if the agent partially complies (push but no PR), the partial state is harder to detect than the full skip.

### Comparable Approaches
Superpowers uses similar "if you find yourself thinking X" verbatim quotation. Claude Code's "self-indictment framing" is the same pattern type. AI-SDLC is distinctive in citing observed-failure task IDs as provenance — most frameworks state the rule without the incident reference.

## Theory Linkage

This interception is a strong indicator of AI-SDLC's **error-theory** position toward the psychological end of the spectrum at the prompt layer (the framework names specific bad thoughts) while simultaneously committing to architectural defenses (JSON validation, pre-push hooks). The combination — psychological framing in the prompt + structural enforcement at the boundary — is the framework's signature error theory: "agents will reason themselves into scope truncation; catch the reasoning *and* refuse the truncated output."
