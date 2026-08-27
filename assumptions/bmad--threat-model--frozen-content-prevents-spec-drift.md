# Assumption: Frozen-After-Approval Content Is Necessary to Prevent Agent-Driven Spec Drift

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md
- **Lines**: 28-29
- **Quote**:
> - **A**: Rename `{wipFile}` to `{spec_file}`, set status `ready-for-dev`. Everything inside `<frozen-after-approval>` is now locked — only the human can change it.

### Supporting Evidence
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-03-implement.md, Lines 11
> Content inside `<frozen-after-approval>` in `{spec_file}` is read-only. Do not modify.

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 41-42
> - **intent_gap** — Root cause is inside `<frozen-after-approval>`. Revert code changes. Loop back to the human to resolve.
> - **bad_spec** — Root cause is outside `<frozen-after-approval>`. Before reverting code: extract KEEP instructions for positive preservation...

- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/step-04-review.md, Lines 42
> Read the `## Spec Change Log` in `{spec_file}` and strictly respect all logged constraints when amending the non-frozen sections that contain the root cause.

## The Assumption

BMAD assumes that without explicit content locking, agents will modify approved specifications during implementation, causing spec drift -- a gradual divergence between what the user approved and what gets built. The `<frozen-after-approval>` mechanism creates a two-tier spec: frozen content (user intent, acceptance criteria) that only humans can change, and non-frozen content (implementation details) that agents can modify. When review finds problems, the distinction determines the escalation path: frozen-content problems go back to the human; non-frozen-content problems are fixed by the agent.

## Why This Is an Assumption

This assumes agents have a tendency to modify specifications to match their implementation rather than implementing to match the specification. The opposite assumption would be that agents faithfully implement specifications without modifying them, making content locking unnecessary. Another opposite would be that agents should be allowed to modify specs when they discover implementation issues, treating specs as living documents rather than contracts. BMAD's position is that user-approved content is sacrosanct and must be structurally protected from agent modification.

## Implications

The frozen-content mechanism creates a formal distinction between user intent and agent-managed implementation details within the same document. This enables a sophisticated review loopback system: intent_gap findings (frozen-content issues) require human intervention, while bad_spec findings (non-frozen-content issues) can be auto-corrected by the agent. The Spec Change Log tracks all agent modifications to non-frozen content, creating an audit trail. This architecture assumes specs are contracts with legally distinct sections -- some binding (frozen), some advisory (non-frozen).

## Dependencies and Conflicts

### Depends On
- Agents respect the `<frozen-after-approval>` marker
- The frozen/non-frozen distinction captures the right boundary between user intent and implementation detail
- Agents do not find workarounds to modify frozen content indirectly

### Conflicts With
- Living document approaches where specs evolve during implementation
- Frameworks that trust agents to maintain specification fidelity without structural enforcement

### Related Patterns
- `<frozen-after-approval>` content locking
- Two-tier spec architecture (frozen intent + modifiable implementation)
- Intent_gap vs bad_spec classification in review
- Spec Change Log for audit trail of agent modifications

### Related Interceptions
- `<frozen-after-approval>` as structural anti-modification interception
- "only the human can change it" as authority boundary interception
- Spec Change Log as audit trail interception

### Theory Linkage
- Agents will rationalize specification changes to match easier implementations
- Structural enforcement is more reliable than instruction-only enforcement for content protection
