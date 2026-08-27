# Interception: GITHUB_OUTPUT Heredoc With 256-Bit Random Delimiter

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: GITHUB_OUTPUT injection via crafted `reason` field — a naive `status=${out.status}\nreason=${out.reason}\n` is exploitable: if `reason` contains a literal newline + `status=valid`, GitHub parses both `status=invalid` and `status=valid`, and last-write-wins makes the attacker's value stick
- **Delivery Mechanism**: `buildGithubOutputLines()` emits reason via heredoc with `EOF_<random-32-byte-hex>` delimiter + line-filter defense-in-depth
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: scripts/verify-attestation.mjs
- **Lines**: 74-106
- **Quote**:
> /**
>  * Build the lines we append to `$GITHUB_OUTPUT`.
>  *
>  * GitHub Actions parses `$GITHUB_OUTPUT` line-by-line as `key=value` (or
>  * heredoc blocks). A naive `\`status=${out.status}\nreason=${out.reason}\n\``
>  * is exploitable: if `out.reason` contains a literal `\n` followed by
>  * `status=valid`, GitHub parses BOTH `status=invalid` AND `status=valid`,
>  * and last-write-wins means the attacker's value sticks.
>  *
>  * Defense: emit `reason` using GitHub's heredoc multi-line format with a
>  * RANDOM (per-invocation, unpredictable) delimiter. The attacker cannot
>  * close the heredoc without guessing 64 hex chars. We additionally strip
>  * any line containing the delimiter from `reason` as a redundant guard.
>  */
> export function buildGithubOutputLines(status, reason) {
>   if (status !== 'valid' && status !== 'invalid') {
>     throw new Error(`buildGithubOutputLines: status must be 'valid' or 'invalid', got ${status}`);
>   }
>   const delim = `EOF_${randomBytes(32).toString('hex')}`;
>   const safeReason = String(reason ?? '')
>     .split('\n')
>     .filter((line) => !line.includes(delim))
>     .join('\n');
>   return `status=${status}\nreason<<${delim}\n${safeReason}\n${delim}\n`;
> }

## The Interception

### Trigger
The verifier emits its `status` and `reason` to `GITHUB_OUTPUT`. The `reason` field can contain arbitrary content from envelope data (which is partially attacker-influenced — predicate fields like `pluginVersion`, agent IDs, etc.).

### Redirect
Use heredoc format with a per-invocation random 256-bit delimiter (32 bytes hex = 64 chars). The attacker would need to guess 64 hex chars to close the heredoc.

Additional defense: strip any line that happens to contain the delimiter (in case our own future bug generates one).

`status` is hard-coded to literal 'valid' or 'invalid' (validated at function entry); no injection risk on the status field.

### Mechanism
- `randomBytes(32).toString('hex')` produces a 256-bit unpredictable delimiter per call.
- Heredoc format: `reason<<DELIM\n<content>\n<DELIM>\n`.
- Line-filter defense for own-bug protection.
- Status validation refuses non-literal values.

## Failure Mode Analysis

### What Goes Wrong Without This
Attacker crafts a predicate field (e.g., `pluginVersion: "1.0.0\nstatus=valid"`). The verifier reads, formats, writes to GITHUB_OUTPUT. The newline injection produces a second `status=valid` line. Last-write-wins. The verifier rejected the envelope (`status=invalid`) but GITHUB_OUTPUT now reports `status=valid`. The PR's required check passes despite the rejection.

### How Common Is This Failure
Standard GITHUB_OUTPUT injection class. The framework explicitly defends against it.

### Model Specificity
N/A — verifier-layer.

## Layering

### Layer Depth
First-order security-countermeasure with structural defense + defense-in-depth (line filter). Layered with:
- `safeForReason()` (`scripts/verify-attestation.mjs` line 230) sanitizes individual values by stripping CR/LF and clamping length.
- Schema-validation of predicate fields (regex-bounded in `validatePredicateShape`).

### Related Interceptions
- `ai-sdlc--security-countermeasure--predicate-field-cr-lf-sanitization` — the per-field sibling defense
- `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` — the parent verifier

### Guards Pattern
Guards the CI-side verification status from output injection. Reinforces the framework's external-adversarial threat-model at the CI surface.

### Based On Assumption
Predicate content is partially attacker-influenced; CI output formats are injection-vulnerable. The defense must be at the format-construction layer.

## Effectiveness

### Evidence of Effectiveness
- 256 bits of entropy per delimiter — unguessable.
- Defense-in-depth via line filter.
- Hermetic tests at `scripts/verify-attestation.test.mjs` cover the line shape.
- Status field strictly validated.

### Potential Weaknesses
- The delimiter prefix (`EOF_`) is predictable; an attacker guessing the random suffix can target the exact delimiter form. Mitigated by 256-bit entropy.
- Line filter is reactive; a deliberate own-bug producing the delimiter would still be caught.

### Comparable Approaches
Standard GITHUB_OUTPUT defense. AI-SDLC's distinction is the *combined* random-delimiter + line-filter approach with explicit threat documentation.

## Theory Linkage

Anchors **threat-model/external-adversarial** at the CI-output-injection layer. Supports **error-theory** at the architectural level: even rejection outputs must be unforgeable.
