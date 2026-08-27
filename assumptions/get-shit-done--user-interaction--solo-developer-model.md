# Assumption: Solo Developer with Agent Partnership

## Metadata
- **Framework**: get-shit-done
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: background-assumption
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 9-12
- **Quote**:
> Solves context rot -- the quality degradation that happens as Claude fills its context window. Trusted by engineers at Amazon, Google, Shopify, and Webflow.

### Supporting Evidence
- **File**: get-shit-done/references/checkpoints.md, lines 1-4 — "Plans execute autonomously. Checkpoints formalize interaction points where human verification or decisions are needed." Single human interactor implied throughout.
- **File**: commands/gsd/autonomous.md — The autonomous workflow drives all phases with a single human approving at gates.
- **File**: get-shit-done/references/user-profiling.md — 8-dimension behavioral profiling targets a single developer's style.
- No team collaboration features (no PR review assignment, no multi-user state, no role-based access).

## The Assumption

GSD assumes a single developer working with an AI agent, not a team. The entire interaction model — questioning, checkpoints, UAT, decision gates — targets one human. There are no concepts of team roles, code review assignments, multi-user state, or collaborative decision-making. The user profiling system creates a single behavioral profile, not team profiles. The framework is designed for "engineer + AI" as the productive unit.

## Why This Is an Assumption

Many development frameworks assume team contexts with code review, approval chains, and role separation (architect, developer, QA). GSD could have included multi-user checkpoints ("requires approval from two reviewers"), team-aware state ("assigned to @user"), or collaborative planning. Instead, every interaction point assumes a single decision-maker. This is not inherently wrong — it optimizes for the solo developer + AI workflow that is increasingly common.

## Implications

Simplifies the entire state model — STATE.md needs only track one user's position. Checkpoints are binary (approved/not approved by one person). No merge conflicts in planning artifacts. No access control on `.planning/` files. The `/gsd:review` command delegates to external AI CLIs rather than human reviewers, reinforcing the single-human model.

## Dependencies and Conflicts

### Depends On
- The user has authority to make all project decisions
- No approval chains or compliance requirements beyond the single user

### Conflicts With
- Enterprise development workflows with mandatory code review
- Open-source collaboration models with multiple maintainers
- Regulated environments requiring multi-party approval

### Related Patterns
- Checkpoint system (single approver)
- Autonomous mode (single user can enable full autonomy)

### Related Interceptions
- None directly — the absence of team-related interceptions is itself revealing
