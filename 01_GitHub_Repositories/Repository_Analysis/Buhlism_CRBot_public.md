# Repository dossier: Buhlism/CRBot-public

Inspected 2026-12-04 via README, GitHub tree and selected source pages (`crbot/rl/agent.py`, `state.py`, `train.py`, `strategy/brain.py`, LICENSE). Exact license text is MIT (copyright 2025 Brody); a live-game legal/terms concern remains separate.

- Repo page lists `crbot/vision`, `strategy`, `rl`, game loop, tests and model files; 33 commits on page at inspection.
- Primary actual play path: README documents a rule-based `Brain` for elixir discipline, counters, bridge attacks, spell clusters and counterpushes. Vision parses own hand/elixir and unit/tower screen cues. This scripted brain is the main advertised ?smart bot.?
- Actual RL: `agent.py` defines a 49-action DQN (4 hand slots ? 12 grid points + no-op), MLP 77?128?128?49, online/target networks, Adam, replay buffer and epsilon exploration. `train.py` runs over live `Session`, gets sparse tower-destruction reward (+3/?3) and small elixir-leak penalty; its docstring states terminal win/loss attribution is deferred. During exploration it uses the scripted Brain's action (`guide_idx`), rather than pure random exploration. This is online real-game DQN, not a reproducible offline training simulator and not evidence of a trained-from-scratch offline policy.
- State: `state.py` encodes a 77-float vector: elixir, 4 card slots with costs/ready/role categories, a coarse 4?3 occupancy grid for both sides, tower alive flags, elapsed time and double-elixir flag. It loses precise unit identity, HP and position detail.
- Actions: fixed 4?3 placement grid and hand slot/no-op, insufficiently expressive for precise placements; action legality check primarily affordability. No opponent card-cycle representation.
- Weights: README lists models/ and says legacy DQN checkpoints are incompatible with v2; actual inference loads weights. Reproducibility from random initialization must be checked per train invocation/checkpoint.
- Interaction: BlueStacks/emulator screen capture and clicks, live-game queue/replay loop. This is gameplay automation; current Supercell policy prohibits bots. Do not adopt for live demo absent authorization.
- License: MIT for repository code. Card artwork/assets and game footage retain separate rights; README says card assets pulled from RoyaleAPI asset repo.

**Assessment:** Strong reference for modular screen parsing and a scripted baseline; weak fit for required offline scratch-learning demonstration. Optional DQN's live-session training lacks terminal reward attribution in v1, relies on scripted guided exploration and coarse features. Do not claim the whole bot is learned.
