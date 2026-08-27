# Assumption: Configuration Itself Is Complexity to Be Avoided (Zero-Config Stance)

## Metadata
- **Framework**: Ponytail
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 179-180
- **Quote**:
> **Does it need a config file?**
> No.

### Supporting Evidence
- **File**: README.md, Lines 72 — "The most effort ponytail will ever ask of you:" (followed by a two-line install).
- **File**: hooks/ponytail-config.js, Lines 58-78 — config resolution is `env > config.json > 'full'`; the config file is entirely *optional* and the default ('full') works with no file.
- **File**: skills/ponytail/SKILL.md, Lines 44 — the rule "no config for a value that never changes" applies the same anti-config stance to *generated* code, not just to ponytail itself.
- **File**: README.md, Lines 192-193 — "[MIT]. The shortest license that works." (Minimalism applied even to the license choice.)

## The Assumption

The framework assumes the user wants *zero configuration* — that asking the user to set up a config file is itself a form of the complexity ponytail exists to eliminate. The default mode is 'full' with no file required; a config file exists only as an optional override. This dog-foods the framework's own philosophy ("no config for a value that never changes") onto its own setup: the framework should add no configuration burden, because configuration is complexity.

## Why This Is an Assumption

A configurable framework would expose knobs (which rungs to apply, per-language settings, thresholds) on the assumption that users want control and that defaults can't fit everyone. Ponytail assumes the opposite: that a single sensible default ('full') is right for almost everyone, that configuration is a cost users would rather not pay, and that the *only* control worth exposing is the one-axis intensity dial (and even that is a runtime command, not a config file). The bet is that users prefer a tool that "just works" with no setup over one they must tune — and that exposing many knobs would contradict the minimalism the tool preaches.

## Implications

- Install is deliberately minimal (two commands), and the framework boasts about it ("the most effort ponytail will ever ask").
- The only configuration that exists (`PONYTAIL_DEFAULT_MODE` env / `config.json {defaultMode}`) sets *one* value, and is optional.
- The intensity dial substitutes for configuration — behavior is adjusted by a runtime command, not a settings file.
- The framework applies its anti-config rule recursively to the code the agent writes ("no config for a value that never changes").

## Dependencies and Conflicts

### Depends On
- A single default ('full') fits most users (the user-wants-less-code assumption makes one default plausible)
- The intensity dial covers the user's real need for control

### Conflicts With
- Highly-configurable frameworks that expose many knobs
- A "users need control" assumption

### Related Patterns
- Intensity-dial pattern (the one knob that replaces config)
- Self-applied minimalism (anti-config applied to the framework itself)

### Related Interceptions
- None directly; this is a setup-burden / interaction-design assumption

### Theory Linkage
- Recursive application of the core philosophy: configuration is complexity; the minimalism tool must not itself demand configuration.
