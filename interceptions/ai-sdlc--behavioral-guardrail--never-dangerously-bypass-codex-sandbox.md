# Interception: Never `--dangerously-bypass-approvals-and-sandbox` (Codex Hard Rule)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Operator-or-agent escape via Codex bypass flag — `--dangerously-bypass-approvals-and-sandbox` disables both approval prompts and the sandbox, re-introducing the prompt-injection-to-RCE path the framework defends against
- **Delivery Mechanism**: prompt-text Hard Rule 3 in `code-reviewer-codex.md` and `test-reviewer-codex.md` + error envelope refusing fallback when sandbox unavailable
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/code-reviewer-codex.md
- **Lines**: 29
- **Quote**:
> 3. **Never add `--dangerously-bypass-approvals-and-sandbox`.** Use `-s read-only` exclusively. Even "temporarily for testing" would re-introduce the prompt-injection-to-RCE path.

- **File**: ai-sdlc-plugin/agents/test-reviewer-codex.md (line 29)
- **Quote**: Same rule.

- **File**: Same files, error envelope (lines 133-148)
- **Quote**: "Codex CLI does not support -s read-only sandbox mode. Escalating: operators must not fall back to --dangerously-bypass-approvals-and-sandbox as it enables prompt-injection-to-RCE."

## The Interception

### Trigger
Codex bridge constructs the `codex exec` command. Trigger fires at command-assembly time + at the fallback decision point if `-s read-only` is rejected.

### Redirect
- Never pass `--dangerously-bypass-approvals-and-sandbox`. Use `-s read-only` exclusively.
- If `-s read-only` is rejected (older Codex version), DO NOT fall back to the bypass flag. Return a critical-severity error envelope instead.

### Mechanism
Prompt-level hard rule with explicit rejection of even "temporary" use. The rule names the threat ("prompt-injection-to-RCE") so the model understands the cost of bypass.

The error envelope for the fallback case explicitly tells the operator NOT to bypass — making it harder for an operator-under-pressure to override.

## Failure Mode Analysis

### What Goes Wrong Without This
Codex bridge runs in `-s read-only` mode. The reviewer encounters an edge case where reading a file fails. The agent reasons "I'll just temporarily disable the sandbox to debug." Adds `--dangerously-bypass-approvals-and-sandbox`. Now the reviewer can execute commands embedded in the diff. Prompt-injection RCE is open.

The framework explicitly names "temporarily for testing" as the failure mode it's defending against — the most plausible justification for bypass.

### How Common Is This Failure
Anticipated as plausible. The framework's investment in the explicit prohibition + error envelope reflects expected attempts.

### Model Specificity
Specific to Codex (the only harness with this flag). The hard ban is necessary.

## Layering

### Layer Depth
First-order with explicit anti-rationalisation framing. Layered with:
- The `<REVIEW_INPUT>` data fence (attentional)
- The `-s read-only` mandate (positive direction)
- The error envelope refusing fallback (escalation defense)

### Related Interceptions
- `ai-sdlc--security-countermeasure--codex-bridge-readonly-sandbox` — parent security pattern
- `ai-sdlc--attention-director--review-input-data-fence` — sibling defense

### Guards Pattern
Guards the prompt-injection defense from operator/agent rationalisation. The "even temporarily" framing is anti-rationalisation language.

### Based On Assumption
Operators and agents under pressure will rationalise dangerous flags. Defense must include explicit rejection of the rationalisation, not just the flag.

## Effectiveness

### Evidence of Effectiveness
- Hard rule prominently placed.
- Error envelope refuses the fallback explicitly.
- Same rule in both Codex bridge agents (consistency).

### Potential Weaknesses
- Verbal rule; an operator manually editing the agent file or invoking Codex outside the bridge can bypass.
- Doesn't structurally prevent the flag — relies on the agent following the rule.

### Comparable Approaches
Unique. No other analyzed framework has an explicit Codex-specific bypass-flag prohibition.

## Theory Linkage

Anchors **threat-model/external-adversarial** at the RCE layer. Supports **compliance-theory** at the prompt-level rationalization-refusal: the rule names and refuses the most plausible justification for bypass.
