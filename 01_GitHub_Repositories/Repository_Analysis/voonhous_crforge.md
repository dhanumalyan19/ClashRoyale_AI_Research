# Repository dossier: voonhous/crforge

## Audit record

Source-level review performed 2026-12-04 against commit [`7ca718a43757f2a6afddf69fcd02965c37fb0bcf`](https://github.com/voonhous/crforge/commit/7ca718a43757f2a6afddf69fcd02965c37fb0bcf). A shallow clone was inspected. On Windows, `gradlew.bat :env:installDist` succeeded with Gradle 9.9.3 and an automatically provisioned Temurin Java 21 toolchain. No tests, table-enabled build, benchmark, asset download, or battle simulation were performed.

- Repository: https://github.com/voonhous/crforge
- Code license: Apache-2.0 (`LICENSE`; Java files carry SPDX headers).
- Type: deterministic Java battle engine, RL vector environment, JPype Python package, replay labeler, and a minimal PPO training example. This is a third-party offline simulator, not the official game client.
- Runtime requirements in source: Java 21; Python >=3.10; JPype1, NumPy, Gymnasium 1.x, PettingZoo 1.x. `gradlew.bat` is included. Windows package compilation is verified for core/environment; full table-enabled operation remains unverified.

## What source inspection confirms

### Observations and action space

`env/.../Schema.java` defines schema v4 and a fixed-width int32 observation for each seat. The seat frame rotates/mirrors the arena so each player sees its own towers at the bottom. `SeatView.java` filters the field according to what the player is shown: own units and towers, enemy units except those waiting to deploy, tunnelling trails, projectiles/effects, and enemy HP according to visible health bars. Enemy elixir is estimated from observed plays and game elixir rules, rather than copied from hidden opponent state. The observation includes the seat's hand/deck/queue and public plays. The exported schema is versioned and written to run metadata/checkpoints.

The standard map resource is 36 x 64 routing cells. Actions use an 18 x 32 tile grid: WAIT, each of four hand slots at each of 576 tiles, and two champion-ability actions, for 2,307 discrete actions. The action mask marks legal options. The default mask rule (v2) opens only tiles where placement remains on the chosen tile; mask rule v1 opens every tile of a playable slot and lets the game placement search move the card. `Schema.play(slot,col,row)` shows the encoding.

`LadderEnv.step` accepts both seats' actions on each decision, passes them through the engine's `PlayerCommands`, and advances five 50 ms ticks by default (250 ms per decision). The command is scheduled to run after 20 ticks (one second). Side order alternates per decision to avoid giving one seat permanent command ordering priority. A closed-mask action is treated as an illegal wait and recorded in info. These timing and legality semantics matter to a custom policy and must be held constant in evaluation.

The default reward is sparse terminal match outcome: +1 win, -1 loss, 0 draw; no intermediate reward is added by `LadderEnv.reward`. The example PPO script optionally adds a potential-style tower-HP-balance delta. Truncated/faulted episodes are treated separately by the example rather than labeled as wins.

### Training example

`python/examples/ppo.py` is a real, compact reference trainer, not merely an API stub. It seeds PyTorch/NumPy, constructs a fresh `Policy` object (no pretrained checkpoint is loaded in the training path), uses Adam, masked categorical actions, GAE, clipped PPO updates, evaluation, and checkpoint/log output. The example's MLP uses card embeddings, pooled entity features, 256-wide trunk layers and factorized card-slot/tile logits. It supports random, scripted, wait, and shared-policy self-play opponents. The example deck is fixed and played by both sides. The file itself says it is an example rather than a training framework; it uses one feed-forward policy and does not provide a league/opponent-pool system. Count the exact parameter total from the chosen schema before relying on the PS-AI-02 10M cap; the repo does not claim an independently verified cap for every configuration.

`python/crforge_env/vector.py` wraps direct JVM buffers as NumPy views, and provides schema/config metadata, observations, masks, actions, rewards, dones and info arrays. `gym_env.py` and `parallel_env.py` expose Gymnasium and PettingZoo wrappers. The Python package does not depend on PyTorch; the example adds Torch separately.

## Fidelity evidence and its limits

The README and `docs/compatibility.md` claim exact tick-by-tick matches for supported data versions 17.456.261206 and 17.456.261209, backed by a conformance harness and CI. Source inspection confirms dedicated reference-comparison and coverage-score tasks/workflows exist. I did not run them, so the outcome and throughput claims remain author/CI evidence, not independently reproduced results.

A material reproducibility limit is explicit in `docs/game-tables.md`: the game-data repository holding the tables' source files and recorded reference battles is private and checked out in CI through a read-only deploy key. `crforge-data.lock` pins that private data revision. Users can opt in to building tables from a local source or the game's CDN, but the code license does not license those game assets, and a public checkout alone cannot reproduce the private reference corpus. Confirm access, provenance and rights before depending on it. Do not download assets just to test the candidate until the project has cleared their use.

The README reports roughly 127,000 50 ms battle steps/s on one thread. This has not been reproduced and may not reflect throughput on the team's laptop, vector settings or full training overhead. The successful build emitted Java deprecation/unchecked-operation warnings and Gradle warns deprecated features are incompatible with Gradle 10; the package compiled under Gradle 9.9.3.

## Adoption assessment

**Best environment to audit first; not yet approved for adoption.** Its source-level state/action/reward interface, batched self-play design, masked actions and minimal PPO example align well with a scratch-trained offline demo. The decisive gates remain game-data access/rights, reproducing the claimed fidelity on permitted references, Windows build behavior, target-laptop throughput, and deciding whether this limited rules/version scope fits the hackathon. If these gates fail, do not train against its results as if they demonstrated current live-game skill.

### Source evidence (pinned revision)

- [Schema and actions](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/Schema.java#L64-L145), [action encoder](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/Schema.java#L709-L735)
- [Seat visibility rules](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/SeatView.java)
- [Battle reset and step](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/LadderEnv.java#L758-L970), [terminal reward](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/LadderEnv.java#L2310-L2320)
- [Python vector bridge](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/python/crforge_env/vector.py#L248-L370), [sample PPO model and trainer](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/python/examples/ppo.py#L90-L120) and [training setup](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/python/examples/ppo.py#L237-L275)
- [Game table source and private-data dependency](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/docs/game-tables.md#L10-L27), [table source options](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/docs/game-tables.md#L51-L85)
- [Conformance workflow documentation](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/conformance/README.md)