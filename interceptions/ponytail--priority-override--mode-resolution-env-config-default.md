# Interception: Mode Resolution Precedence — env > config file > 'full'

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: priority-override
- **Target Failure Mode**: Ambiguous / conflicting default-mode configuration — multiple sources (environment, config file, hardcoded default) could each specify the intensity, and without a defined precedence the active mode is indeterminate, risking the wrong constraint strength silently applying
- **Delivery Mechanism**: hook (deterministic resolver in ponytail-config.js)

## Source Evidence

- **File**: hooks/ponytail-config.js
- **Lines**: 58-78
- **Quote**:
> function getDefaultMode() {
>   // 1. Environment variable (highest priority)
>   const envMode = process.env.PONYTAIL_DEFAULT_MODE;
>   if (envMode && VALID_MODES.includes(envMode.toLowerCase())) {
>     return envMode.toLowerCase();
>   }
>   // 2. Config file
>   [...] if (config.defaultMode && VALID_MODES.includes(...)) { return ...; }
>   // 3. Default
>   return DEFAULT_MODE;  // 'full'
> }

## The Interception

### Trigger
Every session start / mode resolution, whenever more than one configuration source could specify the default intensity. Always-on at the config layer.

### Redirect
Resolve to a single mode by fixed precedence: `PONYTAIL_DEFAULT_MODE` env var (highest) > config-file `defaultMode` > hardcoded `'full'`. Invalid values at any tier fall through to the next. The redirect collapses a potentially ambiguous configuration into one deterministic answer.

### Mechanism
Structural — a deterministic resolver function in a hook-shared module, not prompt text. Each tier is validated against `VALID_MODES` before being accepted; an invalid value is ignored and resolution falls through. This is config precedence enforced in code, the most reliable delivery mechanism in the framework (no LLM judgment involved).

## Failure Mode Analysis

### What Goes Wrong Without This
Two sources disagree (env says `ultra`, config file says `lite`) and the agent runs at an indeterminate or wrong intensity — too aggressive (deletes things the operator wanted) or too soft (over-builds). For a framework whose entire effect is the constraint strength, an indeterminate mode is a correctness failure of the framework itself.

### How Common Is This Failure
Config-precedence ambiguity is a routine ops problem (env vs file vs default). The framework treats it as worth a documented, tested precedence — the resolution order is in a header comment (ponytail-config.js:4-10) and covered by unit tests.

### Model Specificity
Model-independent — this is a deterministic code path, the one place the framework does not rely on LLM behavior at all.

## Layering

### Layer Depth
First-order, structural. It underlies the prompt-level interceptions: the resolved mode determines *which* ruleset (and which intensity-filtered rules) get injected by `filterSkillBodyForMode` (ponytail-instructions.js:11-37). So it is upstream of, and enables, the attention-director injections.

### Related Interceptions
- `ponytail--priority-override--explicit-ponytail-command-overrides-default` (the in-session override that sits above this resolved default)
- `ponytail--attention-director--sessionstart-ruleset-injection` (consumes the resolved mode)
- `ponytail--priority-override--explicitly-requested-exempt-from-simplification`

### Guards Pattern
Guards the context-injection pattern by guaranteeing a single well-defined mode to inject.

### Based On Assumption
Configuration comes from multiple sources that will sometimes conflict; the resolution must be deterministic and operator-predictable (env overrides file overrides default is the conventional ops precedence). The framework must always have *a* valid mode, hence the hardcoded `'full'` floor.

## Effectiveness

### Evidence of Effectiveness
Deterministic code with explicit validation gates and a documented order; unit-tested per the framework's test suite (ponytail.md:186, hooks tests). Because it is structural, its behavior is verifiable rather than asserted — the strongest effectiveness class in the framework.

### Potential Weaknesses
Precedence is invisible to the user at runtime unless they read the statusline badge — an operator who set a config file may be surprised an env var overrode it. The `review` mode is valid in config but not in the user-facing intensity table (ponytail.md:223), a small surface for confusion. Resolution is per-host for the *flag-file location* (different dirs per host), which can desync state across hosts.

### Comparable Approaches
Standard config-precedence (env > file > default), identical in spirit to AI-SDLC's YAML-driven governance resolution. Ponytail's is unusually thin because there is exactly one knob (intensity) to resolve.
