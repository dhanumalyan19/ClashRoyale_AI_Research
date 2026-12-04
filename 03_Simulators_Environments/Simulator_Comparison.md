# Simulator comparison

## itzik123/ClashRoyaleAi ? https://github.com/itzik123/ClashRoyaleAi
README/page describes C++ deterministic battle simulator, Python bindings, recurrent PPO, lookahead and a computer-vision bridge. Treat as a simulator, not the live game. Card/mechanics coverage, tick fidelity, action legality, reward API, Windows build and replay parity remain unverified. Highest-value candidate to audit.

## Vashistatejas/CR_RLbot ? https://github.com/Vashistatejas/CR_RLbot
README claims a custom grid-based Python simulator and RL framework. This is likely simpler to run/modify but grid discretization and simplified dynamics can create sim-to-real error. Feature claims were not validated from source.

## Generic Gym/PettingZoo card-game environments
Useful for testing RL code patterns only; they do not simulate Clash Royale mechanics unless explicitly implemented.

A replay analyzer or visual controller is not a simulator. A live screen controller observes an actual match but does not by itself provide fast resettable episodes or rewards. Simulator dynamics must be compared against documented game mechanics and replay traces; do not infer equivalence from a repository title or author claim.


## Vashistatejas/CR_RLbot source findings
Selected `sim.py` and `a2c.py` source confirms a genuine but simplified grid simulator and A2C training loop. Mechanics include 18?32 grid, river/bridges, hand cycling, elixir, simplified unit movement and targeting; `A2CNet` has card, x, y and value heads and runs self-play with GAE. The README calls it a simulator that mimics Clash Royale, but source header describes it as ?Clash-Royale-like?; no independent parity validation. The repository includes a `.pth` trained checkpoint and has no verified license file. It is an educational code reference, not a safe reusable environment for this team without license clearance.


## Keschler/cr-bot ? expanded simulator assessment
This is a separate custom deterministic simulator with a documented observation/action API, recurrent PPO and held-out/exploit-audit workflows. It should not be confused with a real-game API. README explicitly labels v1 `training_ready: false` until fidelity gates pass; the current policy's small-matrix results are simulator evidence only, and the project says general live-game strength has not been demonstrated. Source development is Python 3.12; Windows build is not established. Root license is CC BY-NC 4.0, and dependencies/assets may carry separate terms. See repository dossier. This is the leading design reference, but not an unconditional adoption recommendation.


## New high-priority lead: voonhous/crforge
The project README describes a deterministic Java engine with 50 ms ticks, tick-for-tick replay conformance on supported game-data versions, CI reference battles, a vectorized RL environment/flat-buffer Python wrapper and minimal PPO example. It is Apache-2.0; Java 21 required, and repository includes Gradle Windows wrapper. It does not ship the game's tables; build requires opted-in CDN fetch or local table source. These are README claims not yet reproduced or audited from core source. Prioritize schema/mechanics, asset/data rights, supported version, Windows build, and test/conformance review before selecting it. It may be the strongest reuse candidate if all gates clear.


## crforge RL API schema (documentation inspected)
The environment docs describe `VectorEnv.step` taking both seats' actions for many battles in lockstep, with flat shared buffers and Python NumPy views; 5 physics ticks per policy decision by default. Gymnasium single-seat and PettingZoo parallel wrappers are documented. Its stated role is to provide observations, masks, transitions and fault handling; reward shaping/trainer belongs to the user. This is a strong fit for custom PyTorch training. Source docs must still be checked for reward/terminal schema, supported cards/data tables, Windows behavior and file/data rights. See https://github.com/voonhous/crforge/blob/main/docs/environment.md.
