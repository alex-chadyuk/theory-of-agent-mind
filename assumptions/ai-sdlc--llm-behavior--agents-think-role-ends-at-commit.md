# Assumption: Agents Will Stop at the Commit Boundary Unless Pushed Past It

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 33-37, 95-103
- **Quote**:
> > **Hard rule: you MUST rebase, push, and open the PR. Returning without rebasing, without pushing, or without opening the PR is INCORRECT.** It is not "the orchestrator's job" — it is YOUR job. Rebase + push + PR are not optional cleanup; they are core deliverables on equal footing with the commit itself. A run that ends at the commit step has produced an unreachable artifact and wasted the operator's time.
>
> If you find yourself thinking "my role ends at commit, the orchestrator handles push + PR" — that thought is **wrong** and is the exact failure mode this prompt was rewritten to eliminate.

And:

> ### WRONG behavior — commit landed but no push (do NOT repeat — observed in AISDLC-160, 161, 162)
>
> ```
> [ai-sdlc-progress] commit: a1b2c3d feat(spec): add docs sync (AISDLC-68)
> ... return JSON with commitSha set, prUrl: null
> ... notes: "commit landed on the feature branch; orchestrator handles push + PR"
> ```

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 199-203
> `prUrl` is **REQUIRED** for any successful run. The orchestrator treats `prUrl: null` as a failed run regardless of how many ACs you met or whether the commit landed cleanly.
>
> > **If you returned without `prUrl`, you have failed the task.** Re-read the Definition of Done section at the top of this prompt and execute the push + `gh pr create` you skipped.

## The Assumption

AI-SDLC explicitly names a model-behavioural failure: "my role ends at commit." The framework asserts this is "the exact failure mode this prompt was rewritten to eliminate" and traces it to incidents AISDLC-160, 161, 162. The framework's bet is that an LLM developer agent has an internalised model of "an engineer's job ends at the commit" — a residual from training data full of stop-at-commit examples — and will default to that boundary unless aggressively pushed past it.

## Why This Is an Assumption

This is an `explicit` LLM-behavioural claim — the framework predicts a specific cognitive default ("my role ends at commit") and writes prose specifically to override it. The alternative belief — "agents follow whatever Definition of Done you specify, no special handling needed" — was held in earlier framework iterations and produced 3 observed incidents (AISDLC-160, 161, 162). The provenance trace tells us the framework empirically found that a flat list of "Definition of Done" items wasn't enough; the model's prior was strong enough to ignore items past `commit`. The rewrite layers (a) explicit naming of the failure mode, (b) explicit cost framing ("wasted the operator's time"), (c) explicit "if you find yourself thinking X, that thought is wrong" thought-interception, (d) `prUrl: null` as a hard failure regardless of other success indicators.

## Implications

- The Definition of Done section appears at the *top* of `developer.md` and is repeated near the bottom — bracketed for attention.
- A specific thought-pattern is named verbatim ("my role ends at commit, the orchestrator handles push + PR") and explicitly invalidated.
- WRONG-behavior code blocks show the exact failure mode the framework anticipates, with `notes` content the agent might rationalise into.
- `prUrl` is elevated to a single-point success indicator that overrides claims of completion.
- `developer.md` is bracketed with two "Definition of Done — read this FIRST and last" framings.

## Dependencies and Conflicts

### Depends On
- The LLM's internalised "engineer stops at commit" prior being real (consistent with the framework's incident log).
- Explicit thought-interception prose actually overriding that prior.

### Conflicts With
- The pure structural-compliance view that says "tell the model what to do and trust it" — AI-SDLC explicitly tells the model what *not to think*.

### Related Patterns
- Thought-interception pattern (named thought + corrective redirect).
- Bracketed-emphasis pattern (Definition of Done at top AND bottom of the prompt).
- WRONG-behavior example pattern (show the failure mode verbatim).

### Related Interceptions
- The verbatim thought-interception "If you find yourself thinking 'my role ends at commit'…" is a model-level interception against a named cognitive default.
- The `prUrl: null` = "failed run" rule is a structural interception against the same failure.

### Theory Linkage
Linked to the **error theory** — the framework's modelled failure is psychological (motivated reasoning, role-boundary defaulting), addressed via prose interception. Linked to the **compliance theory** — the framework chooses thought-level intervention (naming and invalidating the bad thought) over structural-only solutions like a wrapper script that pushes for the agent.
