# Pattern: Optional Analysis Phase

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: emergent
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: docs/reference/workflow-map.md
- **Lines**: 22-24
- **Quote**:
> ## Phase 1: Analysis (Optional)
>
> Explore the problem space and validate ideas before committing to planning.

### Additional Occurrences
- docs/explanation/analysis-phase.md, lines 9: "Every tool in this phase is optional, but skipping analysis entirely means your PRD is built on assumptions instead of insight."
- docs/explanation/analysis-phase.md, lines 11-12: "A PRD answers 'what should we build and why?' If you feed it vague thinking, you get a vague PRD — and every downstream document inherits that vagueness. Architecture built on a weak PRD makes wrong technical bets. Stories derived from weak architecture miss edge cases. The cost compounds."
- src/bmm-skills/module-help.csv, lines 11-16: All Phase 1 skills (brainstorming, market-research, domain-research, technical-research, product-brief, prfaq) have `required=false`.
- docs/explanation/analysis-phase.md, lines 54-61: Decision table routing users to the right tool: "I have a vague idea" → Brainstorming; "I know what I want" → Product Brief; "I want to make sure this is worth building" → PRFAQ.
- src/core-skills/bmad-brainstorming/steps/step-03-technique-execution.md, lines 12: "AIM FOR 100+ IDEAS before suggesting organization - quantity unlocks quality"
- docs/explanation/analysis-phase.md, lines 62: "Product Brief and PRFAQ both produce input for the PRD — choose one based on how much challenge you want. The brief is collaborative discovery. The PRFAQ is a gauntlet."

## Pattern Description

BMAD makes its entire first phase — Analysis — optional. This phase contains six workflows (brainstorming, three types of research, product brief, PRFAQ) that explore the problem space before committing to planning. Every one of these workflows is individually optional, and the phase itself can be skipped entirely. However, the framework explicitly warns about the compounding cost of skipping: vague thinking produces vague PRDs, which produce wrong architecture, which produces stories that miss edge cases.

Within the optional phase, the framework offers a spectrum of effort investment: from lightweight product briefs ("the gentler path") to PRFAQ gauntlets that "force customer-first clarity," and brainstorming sessions targeting 100+ ideas. The user self-selects the level of rigor based on their confidence and the novelty of their concept.

## Underlying Theory

Not all projects need the same analytical depth. A well-understood feature addition on an existing product does not need brainstorming sessions or market research. But a novel product concept entering an unfamiliar domain desperately needs all of it. The framework trusts the human to assess this tradeoff — and provides explicit guidance ("I have a vague idea" → Brainstorming, "I know what I want" → Product Brief) to help them choose wisely.

The compounding-cost warning ("Architecture built on a weak PRD makes wrong technical bets") reveals the framework's belief that analysis errors are the most expensive kind — they propagate through every downstream artifact. Making analysis optional rather than mandatory is a bet that the human can reliably judge when this investment pays off.

## Mechanism

### Structure
1. Phase 1 is entirely labeled "(Optional)"
2. Six workflows, each independently optional, each with `required=false`
3. Two paths into planning: Product Brief (gentle) vs PRFAQ (rigorous)
4. Three types of research (market, domain, technical), each standalone
5. Brainstorming targets 100+ ideas with structured technique facilitation
6. All outputs feed into the PRD: "The more analysis you do, the sharper your PRD"

### Enforcement
There is no enforcement — that is the point. The framework explicitly labels Phase 1 as optional and every workflow within it as `required=false`. The only enforcement is the warning about compounding costs, which is informational rather than procedural. Phase 2 (PRD creation) will proceed with whatever input it receives, adapting to the available context.

### Variations
- **Zero analysis**: Skip Phase 1 entirely, proceed directly to PRD creation
- **Targeted analysis**: Run one or two specific workflows (e.g., technical research only)
- **Full analysis**: Run brainstorming, research, and product brief/PRFAQ before PRD
- **Iterative analysis**: "Brainstorming → Research → PRFAQ or Brief" — progressive deepening

## Cross-References

### Relies On Assumptions
- Humans can reliably assess when analysis is worth the investment
- Analysis errors compound through downstream artifacts (cost amplification)
- The PRD workflow can produce adequate output even without Phase 1 input

### Protected By Interceptions
- No hard gates prevent skipping. The analysis-phase documentation serves as a soft interception — a persuasive argument for when analysis matters.

### Composes With Patterns
- Quick Flow bypass (skips Phases 1-3 entirely, an even more aggressive compression)
- PRD validation (13-step validation partially compensates for weak analysis input)
- Implementation readiness check (catches downstream effects of weak planning)

### Instances Across Frameworks
- **Superpowers**: No concept of optional phases. Superpowers' pipeline-with-hard-gates enforces every stage — you cannot skip decomposition or review. This reflects a fundamentally different trust model: Superpowers does not trust the agent (or user) to decide what to skip.
- **Get-Shit-Done**: Uses discovery levels (0-3) to calibrate research depth, which is functionally similar but structurally different. GSD makes research "MANDATORY unless you can prove current context exists" — the default is to research, requiring justification to skip. BMAD inverts this: the default is to skip analysis, with guidance about when to invest. GSD's approach is more conservative; BMAD's is more permissive.

### Theory Linkage
This pattern encodes a real-options theory of software development: analysis is an option — it costs time and produces information that may or may not change the downstream decisions. The framework allows the user to exercise this option when the expected information value exceeds the analysis cost. The compounding-cost warning provides the framework for making this expected-value calculation.

## Economic Attributes
- **Cost Tier**: zero (skip) to high (full brainstorming + research + PRFAQ)
- **When to Skip**: When the concept is well-understood, the domain is familiar, and the team has high confidence in requirements. Also skip when using Quick Flow for small changes.
- **Tradeoff**: Skipping analysis saves significant upfront time (brainstorming alone targets 30-45 minutes of facilitation and 100+ ideas) but risks building on "assumptions instead of insight." The framework explicitly states the cost compounds: vague PRD → wrong architecture → stories that miss edge cases. The user bears the risk of this compounding cost when they choose to skip.
