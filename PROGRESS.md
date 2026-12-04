# Research progress

Research date: 2026-12-05.

## Completed in this pass
- Inspected workspace: expected seven folders existed; no files were present. Added nested organization and workspace guide.
- Web searched GitHub, Hugging Face, official API documentation, and primary research. Opened the key simulator repository, two primary papers, and dataset cards.
- Created CSV inventories and phase documents; synthesized feasibility, gap, risk, and proposed design.

## Important evidence boundaries
- Repository-level details below reflect public README/page material and selected source evidence surfaced during this pass; not every candidate's full tree and training code was audited. Candidates marked PARTIAL/UNKNOWN need direct code inspection before reuse.
- The Hugging Face 224,689-battle dataset and Nov 2026 data snapshot are contemporary, unusually relevant claims. Their dataset card is the basis; re-check file manifest, schema and license before downloading/using.
- No files were downloaded; no local benchmarks, training, match evaluations, or model parameter counts were performed.
- Simulator parity claims are project claims, not independently established here.

## Next steps
1. Audit promising repositories at file/function level, pin commits, verify SPDX/license and run only in a disposable environment.
2. Inspect replay dataset manifests and NPZ schema; verify provenance and rights with hackathon organizers.
3. Select target game version/cards and legal demonstration mode.
4. Validate simulator against held-out replay outcomes and transitions before training.
5. Prototype a small policy and document random initialization, parameter count, seeds, and reproducible evaluations.


## Follow-up completed 2026-12-04
- Expanded public-page audit for `itzik123/ClashRoyaleAi`: repository layout, MIT claim, Windows setup requirements, observation/action details, claimed 1.85M PPO, status limitations, documented known expected-fail defect, and real-account automation warning. Added a dedicated dossier.
- Deep-read the Cochon123 HF dataset card: raw and cleaned counts, fields and licensing distinction between code/package MIT metadata and game replay terms.
- Deep-read the AlphaClash dataset card: video/sidecar format and 415 GB total displayed size; bulk download is not appropriate for this laptop without a specific subset and rights clearance.
- Remaining: source-code-level inspection via clone/API of candidate projects, verify the 224k IL dataset card and archive/schema, confirm current game rules from official docs, and organizer clarification on whether simulator-only play meets the event. No downloads, builds or training performed.


## Follow-up completed 2026-12-04 (continued)
- Rechecked alpha-CR IL_Replay v2 dataset card in detail. Corrected total decision count to 376,781,270 across strict and relaxed subsets (the previous report quoted only the strict split). Added replay-engine balance drift, exact/cut outcome counts, loss-weight caveat, snapshot cadence, sidecars and multi-dozen-GB storage footprint to gap analysis.
- Attempted a justified shallow clone of the leading simulator source; blocked because Git is not installed. No files were downloaded. README indicates concrete trainer/module paths, but actual model and optimizer code remain unaudited.
- Main project remains feasible as a narrowed offline study; dataset licensing and simulator validation are still blockers for reuse claims.


## Follow-up completed 2026-12-04 (source audit)
- GitHub REST tree API worked despite Git being absent. Fetched selected raw source files into `01_GitHub_Repositories/Important_Source_Code/ClashRoyaleAi/`, including model, PPO, trainer, environment wrapper, reward shaping, seeding, config, and license. This is a justified partial source snapshot, not a complete clone.
- Confirmed from implementation that a real model class and PPO update/Adam training loop exist; trainer initializes the network before optional checkpoint restore. Separate fresh-training from resume/league stages when describing ?from scratch.?
- Confirmed game action legality masks, categorical card/placement heads, recurrent processing and shaped reward terms from source. Did not execute the code or independently count parameters.
- Still unverified: pinned revision/hash, exact 1.85M parameter count, runtime/build on this laptop, simulator parity, and independent reproduction of performance claims.


## Follow-up completed 2026-12-04 (paper and current rules)
- Read the full IJCAI paper sections on environment, state/action, SEAT architecture, reward and experiment results. Added its narrow scope and proper interpretation: same decks, custom Lua sim, 10 games per matchup, artificial opponents; reported win rates are not transferable to live skill.
- Checked Supercell's current official Elixir help and Terms/Safe and Fair Play pages. Updated mechanics and risks: elixir multiplier schedule is mode-sensitive; gameplay bot automation prohibited under current terms, so use offline demos absent explicit authorization.


## Follow-up completed 2026-12-04 (second simulator source)
- Audited Vashistatejas/CR_RLbot README plus `sim.py`, `a2c.py`, `bot.py`; added selective source snapshot and dossier. Confirmed actual A2C model/training loop and documented simplified grid dynamics/action masks.
- Flagged bundled checkpoint (not suitable for scratch claim), no explicit license grant, low visible maintenance signal and Roboflow API requirement for vision path. Updated simulator comparison and feasibility assessment.


## Follow-up completed 2026-12-04 (third implementation source)
- Audited Buhlism/CRBot-public repository tree, MIT text and source for DQN, state encoding, live training and scripted brain. Confirmed the advertised main play brain is rule-based; the optional DQN is a separate 49-action live-session trainer with guided exploration, coarse state and terminal win/loss attribution deferred in v1. Added a repository dossier and corrected capability interpretation.


## Follow-up completed 2026-12-04 (Keschler/cr-bot deeper review)
- Read the project and simulator README plus root license page. Added dossier, environment assessment and updated recommendation/feasibility.
- Key result: strongest documented trainable environment so far (custom deterministic simulator + recurrent PPO + public actor/private critic + legality masks/eval/exploit auditing), but project explicitly marks simulator `training_ready: false` pending physical-fidelity gates; checkpoint metrics are simulator-only. Root license is CC BY-NC 4.0; Windows source build is not established. Do not reuse code/checkpoints until terms are checked and credit retained.


## Final discovery pass (2026-12-04)
- Additional GitHub/Hugging Face/Kaggle searches surfaced `voonhous/crforge` as a high-priority new simulator candidate (Apache-2.0, vector RL API, claimed replay conformance; separate game-table provenance needed). Added dossier and changed simulator ranking. Only public README/docs summary checked; core source, environment schema, dataset license, and local build remain unverified.
- Search also surfaced Hasty-CR and other emerging repositories. Hasty-CR README says only Null's Royale/private server tested and contains client memory reading/live tapping; not selected as training-environment recommendation. New discoveries demonstrate the repository search is not an exhaustive census; prioritize crforge audit next.


## Dataset and environment closeout (2026-12-04)
- Added VanguardX101/IL_Replay with exact card claims and missing-license issue evidence; added chrisrca frame dataset with card/coordinate labels and 1.88 TB total size. Clarified game-footage rights separate from platform license labels.
- Read crforge environment manual: vectorized two-seat stepping, 5-tick decisions, flat buffers/Python array views, Gym/PettingZoo, replay labeling; no reward shaping/model/trainer bundled as a turnkey agent.
- No external dataset is currently cleared for direct project use; no large data downloaded. Core data should be generated from chosen simulator after fidelity and license gates.


## Desk-research closeout (2026-12-04)
- Completed the requested workspace deliverables across repository, dataset, simulator, papers, mechanics, training, feasibility, hardware, risks, and consolidated report folders. CSV inventories are provided instead of XLSX (Excel opens them directly).
- Recommendation: audit crforge first, then choose only after source-level fidelity, game-table provenance/rights, reward/action schema, and Windows build gates pass. It is not yet verified or adopted.
- Current best plan: build the team's own sub-10M randomly initialized policy and training/evaluation code; generate transitions in a validated offline simulator; optionally use cleared replay data for imitation or validation. Demonstrate offline play. Do not claim live-game strength from simulator results.
- Research completeness: substantial desk research, not exhaustive census or implementation validation. Several repository dossiers are documentation-only or selective-source audits. No simulator build, full source audit of every candidate, dataset download/schema audit, physical-fidelity experiment, training run, or benchmark was performed. Rights and hackathon-rule clearance remain open.
- No further research action is represented as complete until the relevant source/build/data evidence is collected.


## crforge source audit follow-up (2026-12-04)
- Shallow-cloned and reviewed crforge at commit `7ca718a43757f2a6afddf69fcd02965c37fb0bcf`; inspected `Schema.java`, `SeatView.java`, `LadderEnv.java`, `VectorEnv.java`, Python vector/Gym/PettingZoo wrappers, `examples/ppo.py`, Java/Gradle configuration, table documentation and conformance docs. No build, tests, benchmark, or game-asset download was run.
- Confirmed source schema v4 and default mask v2; 18x32 placement grid gives 2,307 actions: WAIT, four card slots x 576 cells, and two champion abilities. Both seats act each decision; the default advances 5 ticks (250 ms), and accepted commands run 20 ticks later (1 s). Default environment reward is terminal +1/-1/0.
- Confirmed a minimal fresh-policy PPO example (seeded model, Adam, GAE/clipped PPO, evaluation, random/scripted/wait/self-play modes, optional tower-balance shaping). It is a feed-forward example, not a full trainer framework or this team's trained policy.
- Major blocker clarified: crforge code is Apache-2.0, but source docs identify the game-table/reference corpus repository as private. The public build can take opt-in CDN or local data; those assets have separate rights, and we cannot reproduce full reference conformance without permitted traces/access.
- Updated repository dossier, simulator comparison/recommendation/inventory, feasibility report, final report and README. Next gate: confirm hackathon/data permissions, then only if cleared run a Windows build and compare a permitted reference subset; no model work or live-game automation started.


## Local crforge prerequisite check (2026-12-04)
- Windows environment reports Python 3.12.10 and Temurin Java 25.0.1 on PATH. crforge's Gradle toolchain targets Java 21; a Java 21 installation/download path is not confirmed. gradlew.bat exists in the upstream clone.
- No build, test suite, or data fetch was run. Local Python meets the package's declared >=3.10 requirement; Java/toolchain and game-data access remain open.


## Windows package-build follow-up (2026-12-04)
- `gradlew.bat :env:installDist --no-daemon --console=plain` succeeded at the pinned crforge commit. The task graph and build did not run tests or table generation. Gradle 9.9.3 used Foojay to provision Temurin Java 21 despite the system runtime being Java 25; Python 3.12.10 satisfies the package minimum.
- Build produced the core/env install distribution. Compiler emitted deprecation and unchecked-operation notes; Gradle reports deprecated features that will not work with Gradle 10. No game tables, reference traces, data downloads, or battles were involved.
- This verifies Windows compilation/package installation only. Table-enabled simulator startup, private reference access/rights, conformance, throughput and training remain open.

## Fallback source and parameter audit (2026-12-04)
- Pinned `itzik123/ClashRoyaleAi` to upstream `main` commit `ec28641b59e08967dca6b9b8c86d10f2f391182e`. GitHub tree/API inspection succeeded; the local `python_ai/models/net.py` blob matches upstream blob `12b42dcdd2ab84992c53db2d1a76112053713cff`. A full clone retry failed at the transport layer, so this remains a selective source audit.
- Verified engine dimensions from the pinned headers: 21 channels, 34x18 board, 4-card hand, 185 card IDs, 10 extra scalars, and a 370-scalar opponent-cycle block. The default network uses a 256-wide LSTM and two dilated context blocks. The shipped deck has no Champion/Hero ability heads.
- Independently summed declared trainable tensor dimensions: `MicroRoyaleNet` default = **1,899,992 parameters**. Optional Champion/Hero ability heads add 514 each, maximum 1,901,020. The count is static source arithmetic, not a runtime instantiated count; either way it is comfortably below PS-AI-02's 10M ceiling. This is not our project-owned model and no weights were trained.
- Updated the candidate dossier, inventory, simulator comparison, recommendation and final report. Remaining gates for this fallback: native Windows build, simulator parity/coverage, throughput, asset provenance and independent performance reproduction. No tests or simulation were run.
- Checked local build prerequisites: Python and Git are available, but CMake, MSVC `cl`, `vswhere`, and common VS2022 C++ installation paths were not found. The native build was therefore not attempted; installing a C++ toolchain is the next environment prerequisite.
- This update supersedes earlier progress notes saying the source was unpinned and its parameter count unverified.

## Dataset schema and feasibility closeout (2026-12-05)
- Rechecked the current alpha-CR IL_Replay v2 card and documented its schema: both-seat NPZ snapshots, 40 seat keys, 250 ms cadence, action labels, per-game manifest fields, quality-check claims, unit-state sidecars, and v11 sidecars.
- Card reports 224,689 games / 376,781,270 decisions and publisher-side integrity checks with zero failures. These remain card claims: HF metadata API returned 401 here, so no manifest, quality JSON, archive, or NPZ was retrieved or independently parsed. No bulk data was downloaded.
- Added constraints/caveats: `opp_hand_ids` needs an information-leak audit; labels/snapshots do not constitute a fully specified reward-bearing RL tuple; strict and relaxed exports differ; engine balance drifts and only 5,777 exact outcomes are reported.
- Documented size: 88.5 GB compressed for the basic game + unit-state archives, around 89 GB more after extraction, 2.32 GB v11 sidecars, and ~1.7 TB to materialize all unit-state arrays. Not suitable for this laptop as a full-corpus input.
- Dataset research deliverables are now complete to public-card/schema-documentation level. No dataset is approved for use: alpha-CR is `other`, VanguardX101 has no declared license, and replay/footage rights require separate clearance. Do not download/use these sources unless terms are clarified. The next dataset step depends on written rights clearance and a permitted small-sample file audit.

## Simulator data plan (2026-12-05)
- Added `02_Datasets/Simulator_Transition_Schema.md`, a proposed record/manifest format tied to crforge's pinned observation, legal-action mask, timing, and reward interface. It includes seed/data provenance, both-seat self-play handling, delayed-action trace fields, leakage checks, and episode-level validation criteria.
- Refined it from pinned `Schema.java`: schema v4 is an int32 header plus up to 200 entity rows of 34 ints each; the v2 legal-action mask is a separate 2,307-byte vector; action 0 is WAIT, then four 576-tile hand-slot blocks, then two ability actions. The exact runtime observation length and field map must still be stored from the built environment.
- This is a design artifact only. No collector, simulator transition, or dataset shard has been implemented or generated; the plan remains conditional on written game-data rights and offline-demo approval.

## Replay rights audit (2026-12-05)
- Added A1A2CV3/IL_Replay_1115 to the comparison and inventory: the card reports 156,160 replays / 10,976,839 events / 563 MB, but Apache-2.0 is scoped to contributor documentation/compilation and the replay records are RoyaleAPI-sourced.
- RoyaleAPI support says its replay records cannot be provided for reuse. Updated the gap analysis, collection plan, and final report: public replay dumps are no-go absent written rights-holder permission; simulator-generated data is the only recommended path, conditional on clearing game-table/assets and offline-use rights.
- No dataset was downloaded, parsed, generated, or used for training. The dataset deliverable is a documented research/collection plan, not a finished training dataset.
