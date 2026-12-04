# Technical feasibility report

## Verdict
A constrained demonstration is technically feasible; a robust live-game agent that learns broadly from scratch is high risk. The decisive bottleneck is obtaining a validated, repeatable training environment and correctly aligned action/state data, rather than the 10M parameter ceiling or laptop GPU.

## Answers
- **Suitable simulator?** crforge now has a source-level audit at a pinned commit: its Java battle core, seat observations, 2,307-action mask, vector API and minimal PPO example are real code. The core/env package builds on Windows, but table-enabled runtime, asset rights, reference-corpus access, parity and target-laptop throughput remain open; no candidate is yet approved for adoption.
- **Enough data?** Public replay/action sources are numerous, but rights are unclear for the strongest structured corpora and they do not all provide faithful full transitions. Generate simulator transitions after environment validation; use replay data only after rights and schema checks.
- **Random init training?** Feasible in principle. crforge includes a minimal example that seeds a fresh PyTorch policy, constructs it without loading a checkpoint, and applies Adam/PPO. This is implementation evidence from another project, not training evidence for this team.
- **Meaningful behavior?** Plausible for fixed decks/cards and simulator opponents; broad current-game competence is not established.
- **Realistic demo?** Offline simulator match with documented policy initialization/training/evaluation is strongest near-term; optional screen-based replay analysis can demonstrate perception. Live automation only if permitted.
- **Original work?** Trainable architecture, initialization, training procedure, evaluation, and integration must be team's own. Reuse simulator/data/assets only with license and rules clearance.

Laptop estimate: suitable for compact model development, not a substitute for checking simulator throughput and data rights. See hardware assessment. No actual training or benchmark performed.


## Candidate comparison update
A second implementation, Vashistatejas/CR_RLbot, contains runnable-looking A2C and a compact Python simulator in its source, but implements only simplified grid dynamics and basic placement legality; a pretrained `.pth` is checked in and no explicit reuse license was found. Thus it is useful for conceptual study, not recommended adoption. crforge source audit is complete at one pinned revision; its adoption gates remain open. Keschler/cr-bot and itzik123/ClashRoyaleAi remain alternatives with separate fidelity, license, and platform caveats.


## Alternative design reference
Keschler/cr-bot remains useful for recurrent-PPO, public-observation and simulator-fidelity design. Its author explicitly marks the ruleset not `training_ready` until physical-fidelity gates pass; published scores are simulator-only. CC BY-NC 4.0 and Windows uncertainty limit reuse. crforge is now the top conditional environment candidate after source review and a Windows core/env package build. Its private game-data dependency and unverified table-enabled fidelity still block adoption.


## crforge source-audit update (2026-12-04)
The audited example advances both seats at 250 ms decision intervals by default, masks 2,307 discrete choices (WAIT, four card slots x 18x32 tiles, two champion abilities), and receives terminal +1/-1/0 outcomes. Commands are delayed one second by the game model. The example applies optional tower-balance potential shaping and provides self-play or scripted/random/wait opponents. This is a practical structure for a compact scratch policy, but no model was implemented or run here.

The code license is Apache-2.0; the game tables and reference corpus are separate, and the source docs identify their repository as private. Rights/access to these data, a permitted reference suite, a Windows build and laptop throughput remain the feasibility bottlenecks. No table-enabled build or test was run in this research pass.
