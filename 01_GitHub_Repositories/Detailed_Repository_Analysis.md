# Detailed repository analysis

Research date: 2026-12-04. This is a triage analysis, not a full source audit for every candidate. A repository README is evidence of author claims, not independent validation.

## Strongest candidates

### itzik123/ClashRoyaleAi ? simulator and agent research candidate
URL: https://github.com/itzik123/ClashRoyaleAi
The repository landing page describes a fast deterministic C++ battle simulator with Python bindings, recurrent PPO, lookahead search, and a computer-vision bridge. This is directly relevant to offline training, but is a simulated implementation and must not be equated with Supercell's live game. Inspect `README`, C++ engine, Python bindings, training scripts, tests and license before reuse. In this pass the public page was opened, but exact feature parity and legal provenance were not independently checked.

### Buhlism/CRBot-public ? live visual automation, scripted strategy, optional RL
URL: https://github.com/Buhlism/CRBot-public
README claims OpenCV HUD/card/troop/tower perception, rule-based strategy, automated emulator control, and optional DQN trained on real rewards with scripted exploration. It also explicitly says legacy DQN checkpoints are incompatible with v2. This is a live automation project, not proof of competitive learned play or from-scratch reproducibility. Capability claims remain README-level pending inspection of `crbot/rl`, optimizer/checkpoint code, action mapping, and license. Automated gameplay may violate game terms; prefer replay/offline demonstrations unless rules allow.

### Keschler/cr-bot
URL: https://github.com/Keschler/cr-bot
README search evidence describes CV from phone frames, a `PolicyObservationV2`, and actions `WAIT` or `PLAY(card_slot,(column,row))`. Promising explicit state/action interface. Training details, simulator parity, model and license are UNKNOWN pending source audit.

### Vashistatejas/CR_RLbot
URL: https://github.com/Vashistatejas/CR_RLbot
README search evidence claims custom grid-based Python simulator and end-to-end RL framework. ?Accurately mimics? is an author claim; fidelity needs validation. Inspect `sim.py`, environment API, rewards, training loop, checkpoints, model init and license.

### Duncan-17/clash-royale-ai-bot
URL: https://github.com/Duncan-17/clash-royale-ai-bot
README search evidence describes raw-pixel play, YOLOv8 detection, state tracking and emulator control, with detector training docs. Detector training does not establish that its gameplay policy is a learned model. Policy/training status UNKNOWN pending files.

### AndreNijman/CRBot; 0xCyberstan/Royale-RL; Dario-Soatto/clash-royale-bot; EzraGil08/ClashGPT
URLs: https://github.com/AndreNijman/CRBot ; https://github.com/0xCyberstan/Royale-RL-A-Reinforcement-Learning-Agent ; https://github.com/Dario-Soatto/clash-royale-bot ; https://github.com/EzraGil08/ClashGPT-Autonomous-Clash-Royale-Artificial-Intelligence
Search results describe RL/live bot or YOLO + PPO systems, but no implementation-level verification done here. Treat as leads, not evidence of working performance.

## Research implementation distinct from bot repos
2019 IJCAI paper: Liu et al., ?Playing Card-Based RTS Games with Deep Reinforcement Learning,? https://www.ijcai.org/proceedings/2019/0631.pdf. It proposes SEAT with card selection and attention-based card usage, learning from scratch in a Clash Royale setting. Paper evidence is not a currently reusable environment or turnkey code.

## Capability matrix
Values mean evidence located in this pass, not a full certification.


## Deeper public-page audit: itzik123/ClashRoyaleAi (2026-12-04)
The README file tree lists `.claude/`, `.github/`, `docs/`, `include/`, `perception/`, `python_ai/`, `src/`, `tests/`, `tools/`, `web/`, CMake files, `pyproject.toml`, and `LICENSE`. README claims MIT licensing, Windows 10/11 + VS2022 + Python 3.11 build, 132 cards/41 evolutions, 10 Hz ticks, calibrated movement, Gymnasium 13,977-float observations, CNN+LSTM PPO with 1.85M parameters, 612 placement cells and legality masks; it documents a real train command and TensorBoard/replay outputs. The README also reports 715 C++ tests but specifically says one known collision defect is an expected-fail case.

The key qualification is explicit: the current PPO agent ?isn't strong yet? and does not beat competent human players; perception can read elixir/own hand, while opponent placement detection is blocked. README says real account automation breaks Supercell Terms of Service. Thus it is a very strong *offline research lead*, but its engine is a third-party reimplementation and not the live game; validate mechanics and run on the team laptop before adopting. Performance/evaluation numbers in README are project-reported on earlier versions/opponents, not independently reproduced. Direct directory links were not accessible through web extraction in this pass, so exact internal source functions and trainer implementation remain unaudited.

Detailed source: https://github.com/itzik123/ClashRoyaleAi (README sections ?Features?, ?Train an agent?, ?Results so far?, ?Project status?, ?License?, ?Disclaimer?).


## Source checkout attempt
A shallow clone of the selected candidate was attempted into `Important_Source_Code/ClashRoyaleAi`, but this environment has no `git` executable (`git is not recognized`). At the time of this initial note, no source code had been downloaded. A later selective GitHub raw-file snapshot succeeded and is documented below; it confirmed the model, PPO updater, trainer, and wrapper source. The snapshot is selective and not pinned to a commit. The README documents direct train entrypoint `python_ai.trainers.train`, `python_ai/` subtrees `models/`, `rl/`, `trainers/`, `rewards/`, `eval/`, and `envs/`; inspect these files via GitHub raw/API or install Git before adoption.


## Source audit result: confirmed implementation, with qualification
A selective GitHub raw-file snapshot was retrieved after finding that `git` was unavailable. Actual source files verify a `MicroRoyaleNet`, PPO update implementation, Adam optimizer, environment wrapper, reward shaping and deterministic seed utilities. `BaseTrainer.setup` seeds stochastic sources when configured, constructs the model and Adam optimizer before attempting checkpoint restoration. Thus clean runs can begin with fresh framework initialization; resumed runs restore weights, and later self-play stages can inherit trained policies. Read this as proof that training code exists, not proof that a given published checkpoint was trained from scratch or that results reproduce.

The source snapshot is selective and pinned only to `main` as fetched on 2026-12-04, not a commit hash. The reported 1.85M count is still README-only; count parameters from a reproducibly installed environment before comparing to the hackathon cap.


## Second simulator candidate audited: Vashistatejas/CR_RLbot
Public README and selected `sim.py`/`a2c.py`/`bot.py` source were inspected. It really contains an `A2CNet`, an optimizer/update loop and a custom grid simulator, plus a bundled `.pth` checkpoint. Its simulator is a compact ?Clash-Royale-like? 18?32 model at 0.25 s/tick for 180 s, with simple movement/targeting and limited card pool. Observation caps units at ten per side; actions are separate hand/pass, x and y categorical choices with basic elixir/side masks. This proves a small educational A2C pipeline exists, not full game fidelity.

Critical reuse caveats: root shows only two commits; no explicit license file or displayed license grant was found, despite README calling code open source. Do not reuse source/checkpoint until permission is clarified. A trained checkpoint is bundled and cannot be used as evidence of scratch training. Its vision path uses Roboflow inference API, so not fully local. This should be ranked below the C++ simulator for a serious project.


## Source audit: Buhlism/CRBot-public
The repository has MIT license text and a modular tree. Source confirms the README's key distinction: `strategy/brain.py` is a hand-authored strategy and is the ?smart bot? path; `rl/agent.py` separately defines a real DQN with 49 factored actions, 77-float state, two-layer MLP, target network, replay buffer, Adam and epsilon exploration. `rl/train.py` trains on a live `Session`, uses scripted Brain decisions during exploration, assigns tower-kill/leak rewards, and explicitly says terminal win/loss attribution is deferred in v1. Therefore it is not a standalone offline RL simulator, and DQN training evidence must not be attributed to the scripted brain's gameplay. State is coarse: hand role/cost/readiness, 4?3 unit occupancy by side, tower alive flags, time, elixir phase. This is useful architectural reference for perception and baselines, not a recommended way to meet scratch-trained offline PS-AI-02. See dossier for file/function specifics.
