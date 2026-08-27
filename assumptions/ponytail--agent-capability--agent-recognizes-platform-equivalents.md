# Assumption: The Agent Can Recognize Stdlib / Native / Platform Equivalents Across Stacks

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 30-40
- **Quote**:
> Stop at the first rung that holds:
> 1. **Does this need to exist at all?** [...] (YAGNI)
> 2. **Stdlib does it?** Use it.
> 3. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
> 4. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.

### Supporting Evidence
- **File**: examples/date-picker.md, Lines 43-48 — the agent is expected to know the browser ships `<input type="date">` and that it is "Native, accessible, localized, keyboard-navigable, mobile-friendly."
- **File**: examples/caching.md, Lines 61-69 — the agent must recognize `functools.lru_cache` covers a hot-path pure-function cache.
- **File**: skills/ponytail-review/SKILL.md, Lines 35-36 — review tags require naming the exact replacement: `stdlib:` "Name the function," `native:` "Name the feature" (e.g. `Intl.DateTimeFormat`).
- **File**: skills/ponytail/SKILL.md, Lines 49 — "Two stdlib options, same size? Take the one that's correct on edge cases" presumes the agent knows multiple stdlib options *and* their edge-case behavior.

## The Assumption

Each ladder rung is only actionable if the agent has accurate, broad knowledge of what the standard library, the native platform, and already-installed dependencies actually provide — across whatever language/runtime/framework the task lives in. The framework assumes the agent can reliably answer "does stdlib do this?" and "is there a native feature?" for Python, JavaScript, HTML/CSS, SQL, and arbitrary other stacks, *and* can name the specific function/feature that replaces hand-rolled code.

## Why This Is an Assumption

The ladder is only as good as the agent's recall of platform capabilities. A framework doubting this would supply a lookup table of known stdlib/native equivalents, restrict itself to a few well-known languages, or require the agent to verify (run docs search) before claiming an equivalent exists. Ponytail does none of this — it trusts the model's parametric knowledge of standard libraries and platform features to be both broad and correct. The risk it accepts: the agent hallucinates a stdlib function that doesn't exist, or fails to recall a native feature and adds a dependency anyway (the v3 "naive-algorithm tendency" residual in the v4-hardening writeup shows the recall is imperfect even on strong models).

## Implications

- The ladder has no verification step; "Stdlib does it? Use it" is taken on the agent's word.
- Coupled with "reflex, not a research project" (SKILL.md:39), the agent is told *not* to deeply research the equivalent — it must already know it.
- Review/audit skills inherit the same assumption: a reviewer must recognize "hand-rolled thing the standard library ships" to tag it `stdlib:`.
- Failure mode is silent: a missed equivalent looks like ordinary code, not an error.

## Dependencies and Conflicts

### Depends On
- Host is a strong instruction-follower with broad parametric knowledge (the Claude-class assumption)
- Agent applies the ladder as a reflex without research (anti-deliberation interception)

### Conflicts With
- The "reflex, not research project" rule (SKILL.md:39-40) tensions against verifying that a claimed equivalent is real
- Frameworks that require tool-verified claims before acting

### Related Patterns
- Decomposition/elimination-ladder pattern
- The `stdlib:`/`native:` tagged-finding pattern in review/audit

### Related Interceptions
- "reflex, not a research project" bounds how much the agent may deliberate, pushing reliance onto recall
- "Take the edge-case-correct option" guards against recognizing the *wrong* equivalent

### Theory Linkage
- Central to the theory of agent failure: the canonical failures (flatpickr vs `<input type="date">`, 120-line cache vs `lru_cache`) are framed as *recognition* failures the ladder corrects, which only works if the agent can recognize the alternative.
