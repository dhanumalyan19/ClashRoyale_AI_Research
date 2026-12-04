# Technical feasibility report

## Verdict
A constrained demonstration is technically feasible; a robust live-game agent that learns broadly from scratch is high risk. The decisive bottleneck is obtaining a validated, repeatable training environment and correctly aligned action/state data, rather than the 10M parameter ceiling or laptop GPU.

## Answers
- **Suitable simulator?** crforge is the highest-priority candidate to audit: its Apache-2.0 code and vector API are documented, while game-table rights, parity claims, supported content, and Windows build remain unverified. No suitable simulator has yet passed all gates.
- **Enough data?** Public replay/action sources are numerous, but rights are unclear for the strongest structured corpora and they do not all provide faithful full transitions. Generate simulator transitions after environment validation; use replay data only after rights and schema checks.
- **Random init training?** Feasible for a compact policy if a simulator supplies many episodes and a useful reward/teacher. Not demonstrated in this workspace.
- **Meaningful behavior?** Plausible for fixed decks/cards and simulator opponents; broad current-game competence is not established.
- **Realistic demo?** Offline simulator match with documented policy initialization/training/evaluation is strongest near-term; optional screen-based replay analysis can demonstrate perception. Live automation only if permitted.
- **Original work?** Trainable architecture, initialization, training procedure, evaluation, and integration must be team's own. Reuse simulator/data/assets only with license and rules clearance.

Laptop estimate: suitable for compact model development, not a substitute for checking simulator throughput and data rights. See hardware assessment. No actual training or benchmark performed.


## Candidate comparison update
A second implementation, Vashistatejas/CR_RLbot, contains runnable-looking A2C and a compact Python simulator in its source, but implements only simplified grid dynamics and basic placement legality; a pretrained `.pth` is checked in and no explicit reuse license was found. Thus it is useful for conceptual study, not recommended adoption. crforge is the first audit target, not yet the recommended adopted environment. Keschler/cr-bot and itzik123/ClashRoyaleAi remain alternatives with separate fidelity, license, and platform caveats.


## Strongest candidate reassessment
Keschler/cr-bot materially improves feasibility because it documents an offline custom deterministic environment, recurrent PPO, a public actor observation boundary, legal masks, and a disciplined held-out/fidelity pipeline. But that same documentation explicitly says the ruleset is not `training_ready` until physical-fidelity gates pass; the reported scores are provisional simulator-only results. Its CC BY-NC license and Windows build uncertainty are additional adoption constraints. This is a credible research reference, not verified evidence of a faithful current-game simulator.
