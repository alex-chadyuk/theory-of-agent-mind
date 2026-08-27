# Assumption: Agents Will Inadvertently Trip CI-Skip Substring Detectors

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 135-136 (Hard rule 7)
- **Quote**:
> 7. **Never write GitHub Actions CI-skip magic tokens into commit messages.** GitHub Actions parses five literal substrings — `[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]` — case-insensitively, and SUPPRESSES every workflow on commits that carry any of them. That silently disables AI-SDLC's verify-attestation and ai-sdlc-review in one stroke. If you genuinely need to discuss these tokens in a commit body (e.g. an explanatory paragraph), use the **paren-quoted form** instead: `(skip ci marker)`, `(ci skip marker)`, etc. Backtick-wrapping (`` `[skip ci]` ``) does NOT defeat the parser — the literal substring is still present.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md`, "CI marker hygiene" section
> GitHub Actions silently skips ALL workflows when ANY commit body contains `[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, or `[actions skip]` (substring, case-insensitive). Use the paren-quoted form `(skip ci marker)` in commit messages. Backtick-wrapping does NOT defeat the parser. `scripts/check-skip-ci-marker.sh` enforces on push.

- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`, Hard rule 8 — same rule repeated.
- **File**: `ai-sdlc-plugin/commands/execute.md`, Hard rule 7 — same rule repeated.
- `scripts/check-skip-ci-marker.sh` is wired in `.husky/pre-push` chain.

## The Assumption

AI-SDLC explicitly assumes that an LLM agent, when writing a commit message that *discusses* CI-skip behaviour (e.g., a commit body that explains what `[skip ci]` does, or a rebase that pulls a discussion of the tokens into a body), will reflexively reach for backtick-wrapping (the standard markdown convention for inline code) — and that this will NOT defeat GitHub Actions' substring parser. The framework predicts a specific markdown convention will be applied in the wrong context and produce silent CI suppression.

## Why This Is an Assumption

The alternative is to trust the agent to know that `[skip ci]` is parsed by substring, not by markdown awareness. The framework rejects this. The framework's prediction is precise enough to name the exact wrong workaround (backtick-wrapping) and provide the correct one (paren-quoted form: `(skip ci marker)`). The provenance citation (AISDLC-88) shows the rule emerged from an empirical incident. This is a specific *failure-mode prediction* about LLM-generated text: agents apply familiar text conventions (markdown code spans) without modelling the downstream parser's behaviour.

## Implications

- The rule appears verbatim in at least 4 places: `developer.md`, `rebase-resolver.md`, `execute.md`, and `CLAUDE.md`. The duplication itself signals the framework's investment in not letting the rule decay.
- `scripts/check-skip-ci-marker.sh` is the deterministic backstop — even if the LLM forgets the rule, the pre-push hook blocks the push.
- A legacy exemption is documented (`ai-sdlc-ci-attestor[bot]`'s `chore(ci): sign review attestation [skip ci]` commits) to ensure historical commits replayed via auto-rebase don't strand pushes — the framework took care that the gate has no false positives on its own history.
- `execute.md` Step 10 "additionally sanitises any leaked tokens out of the chore-commit body before staging, as defense-in-depth" — multi-layer protection against this single failure mode.

## Dependencies and Conflicts

### Depends On
- GitHub Actions continuing to use substring-based parsing (a platform property the framework cannot change).
- The five literal substrings being the complete set (no surprises like `[ci no]` getting added by GitHub).

### Conflicts With
- Frameworks that don't model platform-text-parsing pathologies at the agent-prompt level.

### Related Patterns
- Named-failure-mode pattern with corrective workaround (paren-quoted form).
- Multi-layer defence pattern (prompt rule + pre-push hook + Step 10 sanitisation).
- Anti-workaround correction ("backtick-wrapping does NOT defeat the parser").

### Related Interceptions
- `check-skip-ci-marker.sh` is the deterministic backstop.
- The Hard Rule 7 prose is a thought-interception against the markdown-convention reflex.

### Theory Linkage
Linked to the **error theory** — a specific psychological failure (applying a markdown convention to a non-markdown parser context) is named and intercepted. Linked to the **compliance theory** — the framework gives the agent a positive workaround (paren form) rather than just forbidding the wrong action; this is structural compliance engineering.
