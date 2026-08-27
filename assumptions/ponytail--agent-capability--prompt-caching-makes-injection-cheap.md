# Assumption: Prompt-Caching Makes Per-Turn Ruleset Injection Cheap

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: background-assumption
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: benchmarks/README.md
- **Lines**: 79
- **Quote**:
> Cost reflects single-shot calls that re-send the skill every time. In real sessions the skill is injected once and prompt-cached, so the cost gap widens further in ponytail's favor.

### Supporting Evidence
- **File**: benchmarks/results/2026-06-12-caveman-vs-ponytail.md, Lines 69-71 — "Remaining ~3.6k floor tax vs baseline on trivial tasks is mostly the benchmark's explicit SKILL.md read — production sessions get rules injected by the SessionStart hook and don't pay it."
- **File**: .opencode/plugins/ponytail.mjs, Lines 46-51 — the OpenCode plugin pushes `getPonytailInstructions(mode)` onto the system prompt *every turn* (`experimental.chat.system.transform`), a design that only makes economic sense if that text is cached.
- **File**: hooks/ponytail-instructions.js, Lines 11-37 — `filterSkillBodyForMode` strips off-mode rows to keep the injected text small, complementing the caching assumption.

## The Assumption

For the Tier-B per-turn-injection hosts (OpenCode, pi), and for the session-start injection in Tier A, ponytail re-presents the same ruleset to the model repeatedly. The framework assumes this is cheap because the injected text is identical across turns and therefore prompt-cached by the provider — so the marginal token cost of re-injecting the constraint approaches zero. The whole "always active, every turn" design depends on injection being nearly free.

## Why This Is an Assumption

Whether injection is cheap depends entirely on a provider feature (prompt caching) that the framework does not control and cannot guarantee on every one of its 13 hosts. The framework's own benchmark *shows* the non-cached case is not free: single-shot calls pay a "~3.6k floor tax" re-sending the skill. The bet is that production deployments front a provider with prompt caching and that the cached path dominates. A framework that didn't trust caching would minimize injection frequency (inject once and rely on the model to retain it) rather than re-inject every turn — but ponytail re-injects precisely because it does *not* trust the model to retain the constraint (the persistence problem), and resolves the resulting cost tension by trusting caching instead.

## Implications

- Per-turn re-injection (OpenCode/pi) is treated as acceptable rather than wasteful.
- The cost story in marketing ("47-77% cheaper") is presented as *understated* for real sessions because of caching.
- The framework still bothers to mode-filter the injected text (cutting off-mode rows), suggesting the author hedges: caching is cheap, but smaller-is-still-better.
- On a host without prompt caching, the per-turn design would carry a real, recurring token cost the benchmark numbers don't reflect.

## Dependencies and Conflicts

### Depends On
- The provider supports prompt caching and the injected text is stable enough to hit cache
- The persistence problem (model drifts without re-anchoring) justifies re-injection in the first place

### Conflicts With
- The LLM-drifts-back assumption forces re-injection; this assumption makes re-injection affordable — they are complementary but jointly load-bearing
- A model-retains-context assumption would make re-injection unnecessary

### Related Patterns
- Context-injection organizational pattern (session-start vs per-turn variants)
- Mode-filtering as a context-budget optimization

### Related Interceptions
- Re-injection is the mechanism behind the persistence-clause interception ("ACTIVE EVERY RESPONSE")

### Theory Linkage
- Supports the cost-sensitivity dimension of the success theory: ponytail measures itself partly on token cost, so it must keep its *own* overhead (the injected ruleset) cheap to net out ahead.
