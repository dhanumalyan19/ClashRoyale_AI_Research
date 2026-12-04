# Recommended training environment

Audit `voonhous/crforge` first based on its Apache-2.0 code license, documented vector RL API, and claimed replay conformance. This is a conditional audit priority, not an adoption decision: verify game-table provenance and rights, supported mechanics/version, action and reward schema, replay conformance evidence, and a clean Windows build. If those gates fail, compare Keschler/cr-bot (strong documented RL design, CC BY-NC and not training-ready) and itzik123/ClashRoyaleAi (selectively source-audited recurrent PPO stack; engine parity and license still need verification).

If unavailable or insufficiently faithful, implement a narrow, explicit subset (fixed decks/cards, arena lanes, elixir, troop movement/attacks, towers, spells) and label it a custom simplified simulator. Validate transitions against hand-authored cases and replay traces. Do not present the resulting performance as live-game competence. Keep the learned policy interface portable to later visual observations, but expect retraining/calibration when simulator and live game differ.


## Updated recommendation after Keschler/cr-bot review
Keschler/cr-bot is now the strongest research candidate on published architecture and audit rigor: custom deterministic environment, public actor/private critic separation, legal action masks, recurrent PPO, reproducible evaluation and sim-exploit controls. However, do not treat it as a production-ready Clash Royale simulator: its author explicitly marks fidelity/training readiness false until physical evidence gates are met. Its CC BY-NC 4.0 license needs interpretation for hackathon use and any modifications/redistribution; vendored components have their own terms. If project reuse is not cleared, implement a smaller fixed-deck environment using the ideas without copying code. Also verify a native Windows simulation path before relying on it (README only documents Linux packaged deployment and Python 3.12 source setup).


## Candidate ranking updated
1. **crforge** ? audit first: Apache-2.0, vector RL wrapper and claimed tick-level reference conformance; game tables are separate and require rights review. Confirm version coverage and Windows setup.
2. **Keschler/cr-bot simulator** ? richer documented RL stack/observation boundary, but CC BY-NC and explicitly not training-ready until physical fidelity evidence is met.
3. **itzik123/ClashRoyaleAi** ? practical Windows setup, mature training stack and claimed broad card support; simulator parity not independently validated.
4. **CR_RLbot** ? educational simple simulator; no license grant verified and pretrained checkpoint bundled.

Do not commit to an environment until source, game-data rights, fidelity, and Windows operation are verified. No local build or benchmark has been run. All evaluation remains simulator-specific.


## crforge API detail
Its environment manual documents vectorized simultaneous two-seat stepping, flat buffers, Python arrays, a 5-tick decision interval by default, Gymnasium and PettingZoo wrappers, and replay labelling. The environment deliberately leaves reward shaping and training loop to the downstream trainer?good for building the team's own model/trainer. Remaining hard checks are reward/result interface, card support, Java/table data rights, clean Windows build and parity evidence.
