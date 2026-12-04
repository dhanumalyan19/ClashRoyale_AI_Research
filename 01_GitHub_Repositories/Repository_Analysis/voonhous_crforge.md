# Repository dossier: voonhous/crforge

Screened 2026-12-04 from public GitHub README/docs index. This is a promising candidate, but this pass did not audit implementation files or independently reproduce its conformance/throughput claims.

- URL: https://github.com/voonhous/crforge
- License: Apache-2.0. README says core uses the game's data tables but does not ship them; the opt-in build can fetch tables from game CDN or use a user-provided local source. Review data acquisition rights separately.
- Type: deterministic Java headless battle simulator plus vectorized RL environment and Python package/example minimal PPO trainer; not official game executable.
- Fidelity claims: 50ms tick, integer time, battles held tick-by-tick against recorded in-game references for supported data versions 17.456.261206 and 17.456.261209 (client 17.456.261206). CI checks reference matches; tens of thousands of conformance battles and coverage metrics are described. Claims are author-reported, not independently reproduced here.
- Performance claim: about 127,000 battle steps/s on one thread; no independent benchmark or target-laptop result.
- Stack/platform: Java 21, Gradle; repo includes `gradlew.bat`; Python wrapper/trainer interacts with JVM env. Windows looks technically plausible, but not built here.
- RL API: vectorized battles with flat buffers and Python wrappers; source docs link environment schema/masks/faults. Need inspect `docs/environment.md`, actual action/reward schema, supported cards and reset semantics before adoption.
- Key limits: supported game table versions are narrow/current only if matching; coverage does not automatically imply every card/mechanic or all current game modes. Game tables are separately sourced and not shipped. The README's term ?game accurate? is a project claim backed by conformance harness, but verify version, dataset rights and edge-case coverage.

**Assessment:** Highest-priority environment for further technical audit because it combines Apache-2.0 code, an actual RL vector env and a falsifiable tick-level replay-conformance process. Better adoption prospect than undocumented/simple grid sims, subject to game-data terms, version coverage, Windows setup and source inspection. Do not reuse its sample model/checkpoints as team's scratch-trained policy.
