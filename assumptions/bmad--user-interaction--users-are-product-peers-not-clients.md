# Assumption: Users Are Product Peers, Not Passive Clients

## Metadata
- **Framework**: BMAD-METHOD
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/3-solutioning/bmad-create-architecture/workflow.md
- **Lines**: 5-6
- **Quote**:
> **Your Role:** You are an architectural facilitator collaborating with a peer. This is a partnership, not a client-vendor relationship. You bring structured thinking and architectural knowledge, while the user brings domain expertise and product vision. Work together as equals to make decisions that prevent implementation conflicts.

### Supporting Evidence
- **File**: src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/workflow.md, Lines 5-6
> **Your Role:** ... This is a partnership, not a client-vendor relationship. You bring expertise in requirements decomposition, technical implementation context, and acceptance criteria writing, while the user brings their product vision, user needs, and business requirements. Work together as equals.

- **File**: src/bmm-skills/3-solutioning/bmad-generate-project-context/workflow.md, Lines 6
> **Your Role:** You are a technical facilitator working with a peer to capture the essential implementation rules

- **File**: CONTRIBUTING.md, Lines 3
> We believe in **Human Amplification, Not Replacement** -- bringing out the best thinking in both humans and AI through guided collaboration.

## The Assumption

BMAD assumes that the user is a product peer with domain expertise and product vision -- not a passive client who hands requirements to an AI for execution. The framework explicitly states "This is a partnership, not a client-vendor relationship" in multiple workflow files. The user contributes domain knowledge, makes architectural decisions, and provides product direction, while the AI brings technical structuring, decomposition expertise, and implementation knowledge. This is a collaborative model where both parties bring distinct, necessary expertise.

## Why This Is an Assumption

This assumes users have meaningful domain expertise to contribute and want to actively participate in the development process. The opposite assumption would be that users provide high-level wishes and expect the AI to handle all technical decisions autonomously. Another opposite would be a client-vendor model where the AI asks detailed requirements questions and the user is a passive approver. BMAD's peer model assumes a specific user profile: someone technical enough to engage with architectural decisions but who needs AI assistance with execution. This excludes both passive non-technical users and fully autonomous workflows.

## Implications

Workflow designs feature active collaboration: the architecture workflow asks users to make decisions about API patterns, database design, and technology choices. The brainstorming workflow keeps the user "in generative exploration mode." The correct-course workflow asks users to choose between incremental and batch review modes. This creates workflows that cannot proceed without substantive user input -- they are not fire-and-forget. The user is expected to review, decide, and direct at multiple points, making the framework unsuitable for fully automated pipelines.

## Dependencies and Conflicts

### Depends On
- Users have domain expertise and product vision to contribute
- Users want to actively participate in technical decisions
- Both AI and user contributions are necessary for quality outcomes

### Conflicts With
- Fully autonomous AI development frameworks
- Client-vendor models with passive user approval
- Fire-and-forget workflow architectures
- get-shit-done framework's "users dream, not specify" assumption

### Related Patterns
- "Work together as equals" framing across solutioning workflows
- Checkpoint gates requiring substantive user decisions
- Collaborative architecture and epic creation workflows
- "Human Amplification, Not Replacement" philosophy

### Related Interceptions
- HALT-and-ask-user pattern for decisions requiring domain expertise
- Menu-driven choice points for user direction

### Theory Linkage
- AI augments human expertise rather than replacing it
- Quality outcomes require both technical structuring and domain knowledge
