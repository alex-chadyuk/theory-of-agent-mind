# Interception: 50 KB Context Size Cap

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: security-countermeasure
- **Target Failure Mode**: Context-bloat denial-of-service / accidental context pollution — a project's `openspec/config.yaml` `context:` field grows unbounded (intentionally or accidentally), getting injected into every artifact-creation prompt, blowing through model context windows, and degrading both performance and reasoning
- **Delivery Mechanism**: structural-constraint (validation in `project-config.ts`)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/project-config.ts`
- **Lines**: 45, 101–110
- **Behavior**: when loading `openspec/config.yaml`, measures `context:` size as **UTF-8 byte length** (`Buffer.byteLength`) against `MAX_CONTEXT_SIZE = 50 * 1024`. If oversized, `readProjectConfig` logs **warnings** and **omits** `context` (does not throw; other fields like `schema` may still parse).
- **Quote**:
> const MAX_CONTEXT_SIZE = 50 * 1024; // 50KB hard limit
> …
>         const contextSize = Buffer.byteLength(contextResult.data, 'utf-8');
>         if (contextSize > MAX_CONTEXT_SIZE) {
>           console.warn(
>             `Context too large (${(contextSize / 1024).toFixed(1)}KB, limit: ${MAX_CONTEXT_SIZE / 1024}KB)`
>           );
>           console.warn(`Ignoring context field`);

The cap prevents oversized `context` from reaching `instruction-loader.ts`; rejection is **soft** (warn + drop), not a hard parse failure for the whole config load.

## The Interception

### Trigger
Activates whenever `openspec/config.yaml` is loaded (i.e., whenever any CLI command needs project context). The trigger is automatic and unavoidable — there is no way to bypass the validation.

### Redirect
Without the cap, a user (or a malicious actor with commit access) could set `context:` to a 500 KB blob that gets injected into every prompt, causing:
- Token-window overflow.
- Lost prompt-text interceptions (the actual workflow rules get truncated).
- Latency and cost inflation.
- Possible prompt-injection leverage (a large context provides more surface area for adversarial content).

The redirect channels the user toward two alternatives:
1. *Per-artifact rules* (`rules.<artifactId>` arrays) — targeted attention rather than blanket context.
2. *External references* — point to docs in the repo from the proposal/design rather than embedding them.

### Mechanism
*Structural-constraint*: byte-length check in `readProjectConfig`. Oversized `context` is **not injected**; the user sees console warnings. This avoids silent prompt bloat, but teams that ignore stderr might wonder why `<context>` disappeared.

The mechanism is interesting because it sits at the boundary between security and quality:
- **Security framing**: defense against context-pollution DoS (intentional or accidental).
- **Quality framing**: defense against agent-attention dilution (large contexts crowd out workflow-specific instructions).

The 50 KB number is a reasoned trade-off: large enough to capture project description + key rules, small enough to leave headroom in modern context windows (which are ~200K tokens; 50 KB is ~12,500 tokens, ~6% of window).

## Failure Mode Analysis

### What Goes Wrong Without This
Without the cap, three failure modes activate:

1. **Accidental DoS**: a user pastes their entire architecture doc into `context:`, doesn't realize it's injected into every prompt, watches latency spike and bills inflate.

2. **Attention dilution**: critical workflow guardrails (e.g., "STOP after creating ONE artifact") become statistically smaller relative to the bloated context, reducing their salience.

3. **Adversarial leverage**: a malicious commit to `config.yaml` plants prompt-injection content. While the cap doesn't prevent injection (see `open-spec--security-countermeasure--no-prompt-injection-defense-absent`), it limits the payload size — a 500 KB hostile context is harder to plant than a 5 KB one.

### How Common Is This Failure
Context bloat is a near-universal failure mode in any framework that injects user-controlled text into prompts. The OpenSpec authors hard-coded a cap, indicating they took the failure mode seriously enough to enforce structurally.

### Model Specificity
Affects all LLMs, but more severely those with smaller context windows or those that treat context-pollution as "all relevant information" (over-weighting injected content).

## Layering

### Layer Depth
First-order security countermeasure with quality-defense secondary effect. It guards the prompt-substrate that all other prompt-text interceptions live in.

### Related Interceptions
- `open-spec--attention-director--project-context-rules-injection` — the mechanism that *uses* the validated context; the cap exists because of this injection
- `open-spec--security-countermeasure--no-prompt-injection-defense-absent` — adjacent absence; the cap limits payload but doesn't filter content

### Guards Pattern
Guards the *prompt-budget* pattern: workflow files assume their interceptions are seen by the agent. If context bloats, the assumption breaks.

### Based On Assumption
- Project authors cannot be trusted to size their own contexts
- Bounded contexts produce more reliable agent behavior
- Cap of 50 KB is sufficient for legitimate use
- Larger context belongs in per-artifact rules or external refs

## Effectiveness

### Evidence of Effectiveness
- Hard-coded numeric **byte** cap on `context:`.
- Oversized `context` is **dropped** with `console.warn` — not injected, so prompts stay bounded even when users paste megabytes.
- Users who monitor CLI output are pushed toward smaller `context` or per-artifact `rules`.

### Potential Weaknesses
- Per-artifact `rules:` arrays are *not* capped (only `context:` is) — a user could push large content into rules to bypass the spirit of the cap.
- The cap is on **UTF-8 bytes**, not token count; pathological inputs can still pack many tokens per byte.
- The cap doesn't apply to content embedded in proposal/design/specs/tasks artifacts themselves — those flow into the agent's context via `contextFiles` and have no comparable size guard.
- 50 KB is generous; a more aggressive cap (10 KB) would reduce dilution further but might frustrate legitimate projects.

### Comparable Approaches
- **Claude Code**: no comparable cap on user rules; relies on hierarchical precedence rather than size.
- **Spec Kit**: no comparable cap on constitution.md or memory files.
- **BMAD**: no explicit cap; agent-loaded files are read on demand.
- **Cursor**: rule files have implicit limits via the host; not user-configurable.

OpenSpec's explicit numeric cap on user-supplied prompt content is **distinctive** among analyzed frameworks — most rely on convention or host-level limits rather than framework-level enforcement.
