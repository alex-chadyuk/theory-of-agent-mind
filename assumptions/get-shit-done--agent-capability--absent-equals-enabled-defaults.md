# Assumption: Missing Configuration Keys Default to Enabled

## Metadata
- **Framework**: get-shit-done
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: docs/ARCHITECTURE.md
- **Lines**: 93-95
- **Quote**:
> Workflow feature flags follow the **absent = enabled** pattern. If a key is missing from `config.json`, it defaults to `true`. Users explicitly disable features; they don't need to enable defaults.

### Supporting Evidence
- **File**: get-shit-done/bin/lib/config.cjs, lines 103-136 — Hardcoded defaults showing `workflow.research: true`, `workflow.plan_check: true`, `workflow.verifier: true`, `workflow.nyquist_validation: true`, etc.
- **File**: agents/gsd-plan-checker.md, lines 319-320 — "Skip if: `workflow.nyquist_validation` is explicitly set to `false` in config.json (absent key = enabled)"

## The Assumption

GSD assumes that the safest default for workflow features is "enabled." When a configuration key is absent, the system behaves as if the feature is turned on. This assumes that more process (research, plan checking, verification, nyquist validation) is always safer than less process, and that users who want a streamlined workflow will actively opt out of features they don't need. It also assumes users will discover these opt-out knobs exist.

## Why This Is an Assumption

The opposite assumption -- "absent = disabled" -- is equally valid and arguably more conservative from a different perspective. Enabling features by default means: (1) new users pay the full token/time cost of every workflow step without consciously choosing to, (2) adding a new feature flag in a GSD update automatically enables it for all existing projects, (3) users may not realize why their workflow is slow until they discover the config documentation. A "disabled by default" framework would be opt-in, ensuring users only pay for features they explicitly want.

## Implications

This pattern means GSD's full workflow pipeline (research, plan-checking, Nyquist validation, verification, UI phase) runs for every project unless users explicitly disable steps. For new users, this provides maximum safety and process quality. For experienced users or simple projects, it creates unnecessary overhead until they learn to configure it. It also means GSD updates that add new feature flags automatically activate new workflow steps in existing projects -- a form of implicit behavior change that could surprise users.

## Dependencies and Conflicts

### Depends On
- Users can discover which features to disable (requires reading documentation or using /gsd:settings)
- The default-enabled features don't cause harmful side effects when unwanted
- Token/time cost of extra workflow steps is acceptable as a default

### Conflicts With
- Minimalist frameworks that start lean and add features on request
- Principle of least surprise (new behavior appearing after updates)
- Cost-conscious workflows where every token matters

### Related Patterns
- Config materialization at project creation (buildNewProjectConfig)
- Settings command for runtime configuration changes

### Related Interceptions
- Config validation in config.cjs ensures only valid keys are set
- gsd-tools.cjs config-get/config-set provide structured access
