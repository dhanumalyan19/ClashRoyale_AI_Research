# Repository dossier: Vashistatejas/CR_RLbot

Inspected 2026-12-04. README and selected source files `sim.py`, `a2c.py`, `bot.py` fetched from GitHub raw into `Important_Source_Code/CR_RLbot/`. No code execution.

- URL: https://github.com/Vashistatejas/CR_RLbot
- Maintenance signal: GitHub page shows 2 commits, 0 stars/forks at inspection; weak public activity evidence.
- License: README says ?original code is open source? but repository page has no displayed license and no LICENSE file in root listing. **No license grant verified; do not reuse code or weights without permission.**
- Model: `A2CNet` in `a2c.py`, shared MLP (STATE_DIM?128?128) with policy heads for card, x, y and value. `train_self_play()` creates a fresh `A2CNet()` and Adam optimizer, runs policy for both sides, computes potential-based rewards, GAE and actor/critic/entropy losses, then backpropagates. The repo also bundles `clash_a2c_update1.pth`; using that checkpoint would not satisfy a fresh-weight requirement. README does not report parameter count or credible evaluation.
- State/action: fixed-size vector of global time/elixir, four card IDs, tower HP and at most ten units per side, each represented by x/y/HP/type/owner. Separate categorical heads sample card/pass and x/y grid coordinates. Masks enforce affordability and own-side y rows, but no full card-specific spell/deploy legality.
- Simulator: `sim.py` implements a 18?32 grid, two bridge centers, 0.25-second step and 180-second match, simple card cycle, movement, targeting and cooldown combat. This is a narrow, approximate custom simulation, not a validated replica; the source comments themselves call it ?Clash-Royale-like.?
- Vision: README says `eyes.py`/`test.py` use screen capture and Roboflow inference; `test.py` requires an API key. This is not fully local and screen inference is separate from simulator training.
- Fit: useful minimal A2C code illustration only. Not a recommended foundation: simplistic mechanics, bundled checkpoint, no explicit license and limited maintenance. Our scratch model must be independently initialized and trained; no checkpoint reuse.
