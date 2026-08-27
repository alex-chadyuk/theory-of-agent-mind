# Interception: Codex Stdin Redirect (Not CLI Args) — ARG_MAX + Shell-Meta Defense

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Shell-metacharacter injection via large diff content passed as CLI args — passing diff content via `codex exec "${PROMPT}"` would be vulnerable to ARG_MAX limits AND to shell-meta interpretation of unescaped content
- **Delivery Mechanism**: `codex exec ... - < /tmp/prompt-file.txt` — stdin redirect with explicit `-` flag instead of CLI argument
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/code-reviewer-codex.md
- **Lines**: 130
- **Quote**:
> - `-` — reads the prompt from stdin via file redirect (avoids ARG_MAX limits on large diffs; avoids shell meta-character injection)

- **File**: ai-sdlc-plugin/agents/test-reviewer-codex.md (line 142)
- **Quote**: Same flag-and-rationale.

## The Interception

### Trigger
The Codex bridge constructs a prompt to send to `codex exec`. The prompt includes a `<REVIEW_INPUT>` block with the full diff content — potentially many KB.

### Redirect
Write the prompt to a temp file. Invoke `codex exec ... - < /tmp/prompt-file.txt`. The `-` flag tells Codex to read from stdin. The shell `<` redirect feeds the file content into Codex's stdin.

This avoids:
- **ARG_MAX**: most systems cap CLI argument length around 1-2 MB. Large diffs would silently truncate or fail.
- **Shell-meta injection**: if the diff contains `$()`, `\`...\``, `;`, `&&`, etc., passing it through the shell as an argument would let the shell interpret it. Stdin redirect bypasses shell interpretation.

### Mechanism
- Write prompt to per-invocation random temp path `/tmp/codex-code-review-prompt-<timestamp>.txt`.
- Invoke `codex exec ... -` with stdin redirect.
- Clean up temp files even on error paths.

## Failure Mode Analysis

### What Goes Wrong Without This
Diff contains `$(rm -rf /)` as a literal string (perhaps a comment or test fixture). Passing it as a CLI arg through bash would invoke the shell's command substitution. Catastrophic.

Less dramatic: diff contains a 100-line block with unusual characters; the CLI invocation fails with "argument list too long" and the reviewer cannot evaluate the diff.

### How Common Is This Failure
Bounded but real. Standard shell-injection class. The framework defends as part of the broader Codex bridge security stack.

### Model Specificity
N/A — this is shell command construction.

## Layering

### Layer Depth
First-order security-countermeasure. Layered with:
- `<REVIEW_INPUT>` data fence (attentional)
- `-s read-only` sandbox (capability containment)
- Bypass-flag hard ban
- Per-invocation random temp paths (path-collision defense)

### Related Interceptions
- `ai-sdlc--security-countermeasure--codex-bridge-readonly-sandbox` — parent security pattern
- `ai-sdlc--attention-director--review-input-data-fence` — attentional sibling

### Guards Pattern
Guards the Codex bridge command construction from shell-meta injection.

### Based On Assumption
Diff content is untrusted and arbitrarily large. Stdin redirect is the structural defense against both length and interpretation attacks.

## Effectiveness

### Evidence of Effectiveness
- Explicit rationale documented in the prompt itself (rare — most frameworks don't explain the choice).
- Stdin redirect is a standard shell idiom.
- Combined with sandbox + fence for defense-in-depth.

### Potential Weaknesses
- Temp file content is briefly on disk; if a different process can read `/tmp` it could see the diff.
- The temp file path uses `date +%s%N` for uniqueness; collision is theoretically possible.
- Cleanup is best-effort; a crash mid-execution leaves the file on disk.

### Comparable Approaches
Standard shell-scripting best practice. AI-SDLC's distinction is the explicit documentation of *why* this approach is used.

## Theory Linkage

Anchors **threat-model/external-adversarial** at the shell-injection layer. Supports **compliance-theory** structure-based.
