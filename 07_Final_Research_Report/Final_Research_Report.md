# PS-AI-02: Clash Royale AI ? Technical Research Report

**Research date:** 2026-12-04  \ **Status:** Desk-research closeout; unresolved validation items are explicit.

## 1. Executive summary
A narrow, offline demonstration is plausible under the 10M parameter limit. A credible route is a legal, deterministic simulator + structured state + factorized card/placement policy, trained from random initialization using planner/imitation guidance and PPO/self-play. The largest risk is simulator/data validity. Public datasets appear to include rich replay reconstructions, but one prominent dataset has unclear license terms. No model was trained and no performance claim is made.

## 2. Problem analysis
PS-AI-02 requires the team's own sub-10M-parameter neural model, random initialization and training. Reusing an environment, documented architecture ideas or properly licensed observations may be acceptable, but pretrained weights cannot substantiate from-scratch training. Preserve initialization seed, parameter count, source/license records, training logs and held-out evaluation. Confirm organizer interpretation of ?play Clash Royale? and whether a simplified simulator qualifies.

## 3. Existing implementations
The strongest training lead found is [itzik123/ClashRoyaleAi](https://github.com/itzik123/ClashRoyaleAi), whose page claims deterministic C++ simulation, Python bindings, recurrent PPO, lookahead and visual bridge. [Buhlism/CRBot-public](https://github.com/Buhlism/CRBot-public) describes OpenCV perception, scripted play and optional DQN; its README notes legacy checkpoints. [Keschler/cr-bot](https://github.com/Keschler/cr-bot) describes an explicit WAIT/PLAY-slot/grid action interface. [Vashistatejas/CR_RLbot](https://github.com/Vashistatejas/CR_RLbot) claims a custom grid simulator. A selective source audit of itzik123 confirms files defining a recurrent policy, PPO updater, Adam optimizer, reward shaping, seeded trainer, and Gymnasium wrapper. Clean setup creates the network before optional checkpoint restore. Selected raw source and caveats are in `01_GitHub_Repositories/Important_Source_Code/ClashRoyaleAi/` and its dossier. Simulator parity and exact parameter count remain unverified. The other project reviews vary in depth: Vashistatejas and Buhlism received selected source review; crforge and Keschler are documentation-level reviews. A detector, rule engine or emulator controller is not evidence of a trained gameplay policy.

## 4?5. Datasets and gaps
The [alpha-CR IL_Replay v2 card](https://huggingface.co/datasets/will8821/alpha-cr-ilr-v2) claims 224,689 battles, both-seat actions and engine state per decision, totaling 376,781,270 decisions across strict and relaxed subsets. The card reports only 5,777 exact outcome reproductions; historical balance differs from its extracted engine, and many recordings drift or are cut with decaying sample weights. Treat it as noisy behavior-cloning data, not universally faithful transitions. The card's `other` license means rights are unresolved. The [Cochon123 replay card](https://huggingface.co/datasets/Cochon123/clash-royale-replays) describes 65,907 files in a 2026 snapshot and states raw actions omit live unit HP/positions/projectiles. [AlphaClash replays](https://huggingface.co/datasets/josefbednar/alphaclash-replays) are video with JSON/deck screenshots and game-footage terms. These assets differ: action history, engine states and video are not interchangeable. Validate schema, upstream provenance, temporal alignment and license before use.

## 6. Simulator
The first candidate to audit is [voonhous/crforge](https://github.com/voonhous/crforge): its documentation describes a deterministic Java engine, 50 ms ticks, a vectorized two-seat RL API and Gymnasium/PettingZoo wrappers, with replay conformance claimed for specified game-data versions. The API guide documents a default five-tick policy interval and leaves reward shaping/training to the project. Its code is Apache-2.0, but game tables are separate and require provenance/rights review. No source-level parity audit or Windows build has been performed.

[Keschler/cr-bot](https://github.com/Keschler/cr-bot) is a useful recurrent-PPO design reference, but the author marks its simulator not training-ready pending fidelity gates, and its license is CC BY-NC 4.0. [itzik123/ClashRoyaleAi](https://github.com/itzik123/ClashRoyaleAi) has selectively audited recurrent PPO source and a documented Windows path, but its engine parity and exact parameter count remain unverified. Generic Gymnasium/PettingZoo APIs are interfaces, not Clash Royale mechanics. Clearly label all simulator results; none establish live-game competence.

## 7. Papers
Liu et al. (IJCAI 2019), [Playing Card-Based RTS Games with Deep Reinforcement Learning](https://www.ijcai.org/proceedings/2019/0631.pdf), proposes SEAT: card selection plus attention-based usage, trained from scratch. [Learning to Play Imperfect-Information Games by Imitating an Oracle Planner](https://arxiv.org/abs/2012.12186) motivates planner-teacher imitation and reports learning from a few hundred battles in its studied settings. Neither paper validates modern simulator parity or provides turnkey permission to reuse weights.

## 8?9. Mechanics, observation and actions
Use documented core concepts (two lanes, King/Princess towers, elixir, rotating hand, troops/buildings/spells, crown outcomes) while rechecking current balance/mode rules. Proposed structured observation: normalized time/elixir/tower HP, entity tokens and masks, hand IDs/costs, legal deployment mask, recent actions and uncertainty. Proposed hybrid action: WAIT or card slot then discrete legal grid cell; translate cell centers through an adapter. Hidden opponent information must stay hidden.

## 10. Training approach
Prefer valid replay imitation or planner-generated labels to bootstrap; then masked PPO/actor-critic with recurrent/factorized heads in a fast simulator. DQN is plausible only for a small discrete fixed action space. Add diverse self-play after stable baselines. Reward terminal outcome plus bounded tower HP/crown deltas; test against fixed baselines on held-out seeds and report confidence intervals. Count actual model parameters; compact networks can remain below 10M, but no implementation was measured.

## 11. Hardware
The i5-12450HX / RTX 3050 6GB / 16GB RAM should support compact policy development and modest training; this is an estimate, not a benchmark. Simulator throughput, data size and any vision model determine practical limits.

## 12. Roadmap
1. Confirm hackathon rules, live automation restrictions and permitted resources. 2. Audit candidate simulator source/license/build. 3. Audit replay dataset terms/schema. 4. Implement fixed-deck environment adapter and scripted/random baselines. 5. Validate transitions against replay cases. 6. Train random-init compact policy with logged seeds. 7. Evaluate across held-out opponents/seeds; compare baseline. 8. Demonstrate offline play and report limits. Add pixel perception/live control only if time and rules permit.

## 13. Limitations and open questions
This pass did not fully inspect every repository source tree, download datasets, test simulator builds, inspect all NPZ fields, obtain legal advice, or train/evaluate a model. Dataset counts are dataset-card claims. Current game values require official version-specific verification. External source URLs and local inventories are linked in the workspace; see `PROGRESS.md`.


## Research update: paper scope and live-play constraint
Full-paper review narrows the 2019 SEAT result: a Lua simulator, equal decks, 8-card fixed group, 10-match pairwise comparisons and only artificial opponents. It factorizes card choice (deep Q-learning) and spatial card use; placement also relies on a grid/attention mechanism and card-specific rules. Reported 70?90% win rates are against three artificial baselines only and should not be generalized to present-day human play.

Current official Supercell support documents elixir x1/x1/x2 across the first three minutes and x2/x3 in the fourth/fifth minutes, with mode exceptions. Supercell Terms and Safe and Fair Play policy prohibit bots/gameplay automation and state account penalties. Consequently, the recommended demonstration is offline simulation or non-interactive analysis unless explicit authorization is obtained.


## Newly surfaced simulator candidate
A search pass found [crforge](https://github.com/voonhous/crforge), a Java 21 deterministic engine with Apache-2.0 license, vectorized RL environment/Python wrappers and claimed 50ms tick-by-tick replay conformance for specified client data versions. Its README says game tables are not distributed and must be sourced locally or fetched from the game CDN; rights and compatibility need review. This candidate merits priority source/API inspection before choosing Keschler or the C++ simulator. Claims have not been independently reproduced.


## Dataset closeout and API detail
The closing source search added VanguardX101/IL_Replay (252,238 replays / 17.84M actions, no declared license) and chrisrca TV frames (52,876 rows in viewer; 1.88 TB total, MIT metadata but game-footage rights separate). Neither is a fully verified permission-cleared end-to-end transition dataset. Do not bulk download. Generate the core RL transitions from the selected environment and use external replay sources only after permission/schema checks.

crforge's environment manual confirms lockstep multi-battle stepping for both seats, Python array views, 5-tick policy decisions by default, and Gymnasium/PettingZoo wrappers; reward shaping and trainer are deliberately external. This supports writing the team's own RL pipeline if license, fidelity, Windows, and table provenance checks pass.


## 14. Consolidated recommendation and research boundary
**Recommended next technical path:** audit `voonhous/crforge` first because its published API aligns with vectorized two-seat RL and its code is Apache-2.0. Adoption is conditional on confirming the exact source revision, supported game data and rights, action/observation/reward semantics, replay conformance, and a reproducible Windows build. If these fail, reassess Keschler/cr-bot and itzik123/ClashRoyaleAi against the same gates; neither is currently a verified drop-in environment.

**What the team must create:** a project-owned policy initialized randomly and kept below 10M parameters; an adapter and reward/evaluation design; controlled training runs with logged seeds; held-out opponent evaluation against transparent baselines; and an offline demonstration. A compact masked actor-critic/PPO policy is a reasonable candidate only after the environment's action interface is confirmed. Imitation pretraining can be considered only with licensed, schema-audited traces. The research has not established that any candidate policy will reach competitive strength.

**Research completion boundary (2026-12-04):** this workspace records a substantial evidence-based desk-research pass. It is not an exhaustive repository census and does not include a local simulator build, complete source audit of each project, full dataset inspection/download, legal clearance, model implementation, training, or benchmark. Those remain explicit engineering/research gates rather than completed findings. See `PROGRESS.md`.
