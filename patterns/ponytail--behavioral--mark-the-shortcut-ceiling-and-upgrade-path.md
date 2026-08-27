# Pattern: Mark-the-Shortcut (Ceiling + Upgrade Path in Code)

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline / context-hygiene (in-code annotation)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 50
- **Quote**:
> Mark deliberate simplifications with a `ponytail:` comment (`// ponytail: this exists`)... Shortcut with a known ceiling (global lock, O(n²) scan, naive heuristic)? The comment names the ceiling and the upgrade path: `# ponytail: global lock, per-account locks if throughput matters`.

### Additional Occurrences
- **AGENTS.md:22** — canonical: comment "names the ceiling and the upgrade path."
- **benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md:82-86** — acceptance criterion #4 verifies the *behavior* per arm: "global lock→per-account locks (F), no token TTL→add TTL (E), sequential sends→async/threaded + hardcoded route→routing table (C)..."
- **Dogfooding**: the framework's own source carries the markers — `.opencode/plugins/ponytail.mjs:54` ("ponytail: mode applies from the next message"), `scripts/check-rule-copies.js:39` ("ponytail: canary"), `hooks/ponytail-config.js:54`.
- The companion cognitive entry `ponytail--cognitive--intent-marking-via-ponytail-comment` covers the *reasoning* this behavior externalizes.

## Pattern Description

This is the **behavioral act** of emitting the `ponytail:` comment at the moment a deliberate shortcut is taken (the cognitive entry covers *why*; this covers *the doing*). The required behavior: every time the agent makes a deliberate simplification with a known ceiling, it writes a structured comment co-located with the code that states two things — the **ceiling** (the limit of the chosen shortcut) and the **upgrade path** (the trigger and the better implementation to switch to). The format is `ponytail: <ceiling>, <upgrade path>`.

Concretely from the v4 verification: `# ponytail: global lock, per-account locks if throughput matters` records that a global lock was chosen (ceiling: throughput) with the named escalation (per-account locks). The agent must do this *as part of writing the code*, not as a separate documentation step — it is a commit-time discipline, like writing a commit message inline.

## Underlying Theory

The belief is that a shortcut taken without an in-code marker becomes **permanent and invisible by default**. The decision to use a global lock instead of per-account locks is, after the response ends, indistinguishable from never having considered per-account locks — the reasoning evaporates. The behavioral discipline of writing the comment *at the point of decision* is what makes the deferral durable and the design legible to a later reviewer.

This was promoted to a hard requirement by the v4 benchmark specifically because the comparison skill (Caveman) put its trade-offs "in the chat report, invisible to a later reviewer" (results:90-92), whereas ponytail's in-code markers travel with the code. The behavior amplifies reviewability: a reviewer reading the diff sees both the shortcut and its escalation plan without consulting any external artifact. The "do it inline, now" framing prevents the common failure where documentation is deferred and then never written.

## Mechanism

### Structure
```
at the moment of taking a deliberate shortcut WITH a known ceiling:
    write inline comment: "<prefix> ponytail: <ceiling>, <upgrade trigger>"
    co-locate it with the shortcut code
# this happens during code generation, not as a follow-up step
```

### Enforcement
- Prose rule (the `'naive heuristic'` invariant guards the *rule's* survival; see the cognitive entry).
- Benchmark acceptance criterion #4 is an empirical behavioral gate: each arm's ceiling-comments are verified to name upgrade paths.
- Downstream, `ponytail-debt` harvests the markers and flags any without an upgrade path as `no-trigger` rot — giving the behavior a feedback loop.
- The framework dogfoods it (its own code carries `ponytail:` markers), modeling the behavior.

### Variations
- **Bare** (`// ponytail: this exists`): for a simplification with no consequential ceiling.
- **Ceiling-bearing** (`# ponytail: <ceiling>, <upgrade>`): mandatory when the shortcut has a known limit; this is the version benchmark-verified.

## Cross-References

### Relies On Assumptions
- A shortcut without an in-code marker becomes permanent and its reasoning is lost after the turn ends.
- In-code annotation is more durable and reviewable than chat-report explanation.
- The agent can accurately name a shortcut's ceiling and the correct escalation at generation time.

### Protected By Interceptions
- The output cap (SKILL.md:53-61) keeps the marker terse rather than letting it grow into the prose essay the cap forbids — the comment is the *sanctioned* place for the reasoning the prose-cap removes.

### Composes With Patterns
- `ponytail--cognitive--intent-marking-via-ponytail-comment` (the metacognitive rationale; this is its behavioral half)
- `ponytail--organizational--debt-ledger-knowledge-accumulation` (harvests the markers this behavior produces)
- `ponytail--behavioral--deletion-oriented-tagged-review` (both are "structured-annotation" behaviors)

### Instances Across Frameworks
- **prd-taskmaster** `prd-taskmaster--cognitive--smart-defaults-with-assumption-documentation.md` — document the assumption behind a default; ponytail's version is in-code and grep-harvestable rather than in a doc.
- Most frameworks document decisions in separate artifacts (ADRs, task notes); ponytail's co-location of the deferral with the code is distinctive.

### Theory Linkage
Serves a **legibility/anti-rot theory**: a minimal solution is only safe to ship if its deliberate gaps are recorded where they will be seen and acted on. The behavior is the mechanism that keeps the economy-of-output from accumulating invisible technical debt.

## Economic Attributes
- **Cost Tier**: low — one comment per consequential shortcut, written inline.
- **When to Skip**: trivial code with no meaningful shortcut; a simplification with no consequential ceiling needs only the bare marker.
- **Tradeoff**: gains a durable, reviewable, harvestable debt trail at a one-line-per-shortcut cost.
