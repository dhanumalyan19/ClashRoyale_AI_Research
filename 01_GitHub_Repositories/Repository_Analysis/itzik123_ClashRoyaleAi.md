# Repository dossier: itzik123/ClashRoyaleAi

**Audited:** 2026-12-04. Selective source audit pinned to upstream `main` commit `ec28641b59e08967dca6b9b8c86d10f2f391182e`; this is not a full checkout or runtime validation.

- URL: https://github.com/itzik123/ClashRoyaleAi
- License: repository `LICENSE` identifies MIT. Recheck vendored `perception/clashroyalebuildabot/` and game-derived assets separately.
- Project type: offline C++ Clash Royale simulator, Gymnasium/RL stack, and a perception bridge.
- Model: [`python_ai/models/net.py`](https://github.com/itzik123/ClashRoyaleAi/blob/ec28641b59e08967dca6b9b8c86d10f2f391182e/python_ai/models/net.py) defines `MicroRoyaleNet`, a 21-channel spatial CNN, branched scalar/card encoder, 256-wide LSTM, masked card/placement heads, value/auxiliary heads, and optional Champion/Hero ability heads. [`python_ai/rl/ppo.py`](https://github.com/itzik123/ClashRoyaleAi/blob/ec28641b59e08967dca6b9b8c86d10f2f391182e/python_ai/rl/ppo.py) implements recurrent PPO updates; [`BaseTrainer.setup()`](https://github.com/itzik123/ClashRoyaleAi/blob/ec28641b59e08967dca6b9b8c86d10f2f391182e/python_ai/rl/base_trainer.py) seeds, constructs the network and Adam optimizer, then attempts checkpoint restoration. A clean phase-1 run without a checkpoint starts from framework initialization; resume and later league stages can load trained weights.
- Parameter cap: the README reports 1.85M. A source-derived count for the checked-in default network is **1,899,992 trainable parameters** (about 1.90M), below PS-AI-02's 10M cap. One or two Champion/Hero ability heads add 514 parameters each (maximum 1,901,020). This is a static count from source tensor dimensions, not a runtime `sum(p.numel())` measurement or a count of the team's model.
- Count inputs: [`ClashEnv.h`](https://github.com/itzik123/ClashRoyaleAi/blob/ec28641b59e08967dca6b9b8c86d10f2f391182e/include/core/ClashEnv.h) and [`CardRegistry.h`](https://github.com/itzik123/ClashRoyaleAi/blob/ec28641b59e08967dca6b9b8c86d10f2f391182e/include/core/CardRegistry.h) define 21 channels, a 34x18 board, hand size 4, 185 card IDs, 10 extra scalars, and 370 cycle scalars; model defaults are a 256-wide LSTM, 64-wide scalar features, two 32->16->16->32 context blocks, and a 24-wide cycle skip. The shipped Hog Cycle deck has no ability heads. The local `net.py` Git blob hash is `12b42dcdd2ab84992c53db2d1a76112053713cff`, matching the upstream tree at the pinned commit.
- Simulator claims: README describes 132 cards, 41 evolutions, 10 ticks/s, calibrated movement, deterministic seeding and legality masks. These do not establish parity with the live game; no differential replay validation was run.
- Windows: README provides a VS2022/Python setup. This workspace has Python but no CMake/MSVC toolchain in PATH or the standard locations checked, so no native build or simulation was performed.
- Performance: README states the current PPO agent is not strong against competent human players; reported experiments were not independently reproduced. It also warns against real-account automation.

## Source evidence

The selected source snapshot is in `01_GitHub_Repositories/Important_Source_Code/ClashRoyaleAi/`; it is partial and includes the repository license. A shallow clone initially failed when Git was unavailable. After Git became available, a second clone attempt hit a transport failure; GitHub's REST tree/raw endpoints were used to inspect and pin the selected source instead.

- `python_ai/models/net.py`: CNN/LSTM policy, placement legality tables, branched scalar encoder, optional ability heads and auxiliary heads.
- `python_ai/rl/ppo.py`: recurrent PPO, categorical action heads, rollout masks, value/entropy/auxiliary losses and gradient safeguards.
- `python_ai/rl/base_trainer.py`: seeded setup, environment creation, `MicroRoyaleNet`, Adam, optional checkpoint load, training loop.
- `python_ai/rewards/shaping.py`, `python_ai/envs/gym_wrapper.py`, and seed/config files: reward terms, Gymnasium interface and reproducibility controls.
- `python_ai/deck.py` at the pinned upstream revision: default deck is `(15, 6, 25, 40, 24, 72, 33, 7)`; `BaseTrainer` creates no ability heads for this deck. `CLASH_DECK` may override it.

### Static parameter breakdown (default deck)

| Module | Parameters |
|---|---:|
| CNN trunk + two dilated context blocks | 14,464 |
| LSTMCell (1,504 inputs, 256 hidden) | 1,804,288 |
| Scalar encoder | 4,862 |
| Card embedding + no-op embedding | 2,976 |
| Card-selection head | 1,405 |
| Placement context, upsampler and high-resolution branch | 19,546 |
| Value head | 281 |
| Auxiliary opponent-card head | 47,545 |
| Cycle identity head | 4,625 |
| Ability heads in shipped default deck | 0 |
| **Total** | **1,899,992** |

The README's 1.85M is a rough or older figure; this calculation describes the pinned source snapshot and the shipped default deck. Exact count changes only when architecture dimensions or ability slots change; one enabled slot adds 514 weights/biases.

## Assessment and remaining gates

This is a promising offline research fallback with verified training code and a source-derived model below 10M. It is not yet a drop-in environment: engine parity, asset/source provenance, Windows build, table-enabled simulation, throughput, and independently reproduced performance remain open. Do not use its trained checkpoints as evidence of the team's scratch training. Keep simulator-only results separate from claims about live gameplay.
