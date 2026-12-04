# Repository dossier: itzik123/ClashRoyaleAi

**Inspected:** 2026-12-04; GitHub public page/README and directory listing, not a local clone or full source-code audit.

- URL: https://github.com/itzik123/ClashRoyaleAi
- Claimed license: MIT (README); recheck vendored `perception/clashroyalebuildabot/` separate license.
- Project type: offline Clash Royale research simulator + Gymnasium/RL stack + perception bridge.
- Layout observed: `include/`, `src/`, `python_ai/`, `perception/`, `tests/`, `tools/`, `docs/`, `web/`, CMake and Python packaging.
- State: README describes structured board/hands/elixir/opponent played-card record; 13,977 floats.
- Actions: card selection plus 612 placement cells, legal masks; no-op documented in direct engine API.
- Learning: README claims recurrent CNN/LSTM PPO, 1.85M parameters, curriculum/search teacher, PFSP self-play, lookahead and distillation; train command and TensorBoard output documented. This is author evidence; we did not inspect optimizer/checkpoint code.
- Mechanics: README claims 132 cards, 41 evolutions, 10 ticks/s, elixir phases, deterministic seeded engine and movement calibration. Simulator parity remains an unverified claim.
- Windows: README provides a PowerShell setup using VS2022 and Python 3.11.
- Testing/maintenance: README lists 715 C++ cases and active research status; one known collision defect is tracked as expected failure. Recent 471 commits listed, but no independent maintenance audit.
- Performance claim: README reports earlier lookahead/search and distillation experiments; not independently reproduced.
- Limitation: author says PPO is not strong against competent human players; opponent placement perception is blocked. README warns real account automation breaks Supercell ToS.

**Assessment:** Highest-priority simulator candidate for an offline hackathon project. Separate simulator results from real-game play. Check organizer rules; do not automate a real account. Before adoption, pin a commit, inspect actual model/trainer/reward files and license, check dependencies and run the published setup locally.


## Source access limitation
An attempted shallow clone failed because Git is not installed in the research environment. The claimed model size/training setup is based on the repository README, not a direct count of parameter tensors or optimizer-step source inspection. Before reusing the environment, inspect trainer, model, reward and evaluation files at a pinned commit.


## Source-level inspection (selected files fetched via GitHub raw, 2026-12-04)
Local selected-source snapshot is in `01_GitHub_Repositories/Important_Source_Code/ClashRoyaleAi/`; it is not a full repository clone. The `LICENSE` file is included.

- `python_ai/models/net.py`: defines `MicroRoyaleNet(nn.Module)`. Observed code includes CNN over spatial board, scalar/card encoding, recurrent 256-wide LSTM, card-selection and placement heads, optional ability heads, and per-card legality masks derived by calling engine placement validation. This is a genuine neural policy architecture.
- `python_ai/rl/ppo.py`: implements PPO categorical heads, recurrent truncated-BPTT update, separate validity/decision/placement masks, entropy and critic/auxiliary terms, and numerical-gradient safeguards. It is not merely a PyTorch import.
- `python_ai/trainers/train.py` + `python_ai/rl/base_trainer.py`: phase-1 environment factories, vectorized Gymnasium environments, trainer loop and logs/checkpoints. `BaseTrainer.setup()` calls `seed_everything(cfg.seed)`, constructs `MicroRoyaleNet(...)`, creates Adam optimizer, then attempts checkpoint restore. Therefore a clean no-checkpoint run starts from the framework's default random initialization; resumed runs restore weights. Exact behavior depends on configured seed/checkpoint presence.
- `python_ai/rewards/shaping.py`: computes reward shaping from deltas in troop/building/tower damage, tower events, elixir spending/overflow, spell and win-condition terms; applies potential-style terms with gamma.
- `python_ai/envs/gym_wrapper.py`: exposes Gymnasium observation/action spaces, seeded reset, engine step and reward.
- `python_ai/trainers/train_selfplay.py`: implements a second-stage league/PFSP path; existing weights/checkpoints may be used in later stages, so distinguish fresh phase-1 initialization from later training.

The claimed 1.85M parameter total was not independently recalculated in this inspection. The current source contains a much more complex/iterated model than a minimal tutorial; project README explicitly says the current agent is not yet strong against competent humans. The code has extensive run/version artifacts, but we have not run it or independently validated the reported results.
