# Assumption: Untrusted Diff Content Is a Credible RCE Path Through Codex Bridges

## Metadata
- **Framework**: AI-SDLC
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/code-reviewer-codex.md`
- **Lines**: 29-30
- **Quote**:
> 3. **Never add `--dangerously-bypass-approvals-and-sandbox`.** Use `-s read-only` exclusively. Even "temporarily for testing" would re-introduce the prompt-injection-to-RCE path.

### Supporting Evidence
- Same rule in `test-reviewer-codex.md` lines 29-30.
- Error envelope when `-s read-only` is unsupported: "Codex CLI does not support -s read-only sandbox mode. Escalating: operators must not fall back to --dangerously-bypass-approvals-and-sandbox as it enables prompt-injection-to-RCE."
- **File**: `ai-sdlc-plugin/agents/code-reviewer-codex.md`, Lines 30-31 (Hard rule 4) reinforces the data-fence convention.

## The Assumption

The framework explicitly names "prompt-injection-to-RCE" as a credible attack path through Codex bridge agents. The threat model: an attacker submits a PR containing malicious instructions in the diff, the Codex bridge reads the diff into its prompt context, Codex follows those instructions, Codex's sandbox is escaped via the `--dangerously-bypass-approvals-and-sandbox` flag, and arbitrary commands run on the operator's machine. AI-SDLC treats this not as a hypothetical risk but as a *named, mitigable attack class* that must be blocked at the prompt-construction layer.

## Why This Is an Assumption

The alternative — "the sandbox is good enough; trust Codex" — is rejected. The framework explicitly names the flag (`--dangerously-bypass-approvals-and-sandbox`), describes its effect (re-introduces the RCE path), and forbids it under any circumstance ("Even 'temporarily for testing'"). The framework also names the data-fence (`<REVIEW_INPUT>`) as the prompt-construction defence and the sandbox flag (`-s read-only`) as the runtime defence — two independent layers because the framework knows either alone is insufficient. The fact that an error envelope explicitly mentions the bypass flag as the WRONG fallback ("operators must not fall back to `--dangerously-bypass-approvals-and-sandbox`") shows the framework anticipates operators reaching for the dangerous flag when the safe path fails.

## Implications

- The Codex bridge agent's prompt construction always wraps the diff in `<REVIEW_INPUT>` tags AND declares the tags are data.
- The Codex invocation always passes `-s read-only` — hardcoded in the bridge's Bash command.
- Failure paths (Codex unavailable, sandbox unsupported, non-zero exit) all return error envelopes that explicitly forbid the bypass flag as a workaround.
- `security-reviewer` has no Codex variant — partly because Codex's o4-mini reasoning depth isn't validated, but also because the framework doesn't want a security review path that depends on Codex's sandbox integrity.

## Dependencies and Conflicts

### Depends On
- Codex's `-s read-only` sandbox being an actually effective isolation boundary.
- The `<REVIEW_INPUT>` fence convention being honoured by the Codex model.
- Codex's safe-mode being available on the installed version (the bridge checks and refuses to fall back).

### Conflicts With
- Frameworks that don't model prompt-injection as a hard threat.
- Operators who would patch the bridge to use the bypass flag "to ship the review."

### Related Patterns
- Named-attack-class pattern (the threat is named and acknowledged).
- Multi-layer defence pattern (fence + sandbox + forbidden-flag prose).
- Refuse-on-degraded-sandbox pattern (error envelope rather than silent fallback).

### Related Interceptions
- The hardcoded `-s read-only` flag is a security-countermeasure against the runtime path.
- The verbatim "Never add `--dangerously-bypass-approvals-and-sandbox`" rule is a behavioural-guardrail against operators or agents reaching for the bypass.
- The data-fence (`<REVIEW_INPUT>`) is the prompt-construction-time security-countermeasure.

### Theory Linkage
Linked to the **threat-model**: this is AI-SDLC's most concrete external-adversarial assumption — a PR author is treated as a potential attacker. Linked to the **compliance theory**: the framework structurally constrains the dangerous behaviour (no bypass flag) AND verbally forbids it (prose rule + error envelope), a belt-and-braces hybrid.
