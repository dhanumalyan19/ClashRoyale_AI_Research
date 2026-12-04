# Simulator comparison

**Research update:** source-level crforge audit at commit `7ca718a43757f2a6afddf69fcd02965c37fb0bcf` (2026-12-04). No candidate build, test suite, benchmark, or game-data acquisition was performed.

| Candidate | What source/docs show | Main value | Blocking caveat | Status |
|---|---|---|---|---|
| [voonhous/crforge](https://github.com/voonhous/crforge) | Java deterministic battle engine; 50 ms ticks; schema v4; 18x32 deployment grid; 2,307 masked actions; two-seat vector env; Gym/PettingZoo wrappers; terminal outcome reward; minimal from-scratch PPO example | Strongest concrete RL interface and documented replay-conformance process; Apache-2.0 code | Requires Java 21 and game tables; data/reference repository is private; asset rights are separate; versions narrow; core/env Windows package build passed; table-enabled runtime, performance and parity not verified | First conditional adoption candidate; source audited, gates open |
| [itzik123/ClashRoyaleAi](https://github.com/itzik123/ClashRoyaleAi) | Selective raw-source audit confirms recurrent policy, PPO updater, Adam, seeded trainer, rewards and Gymnasium wrapper; project README claims deterministic C++ simulator and Windows setup | Existing trainable stack; selected source available for review | Simulator parity, exact parameter count and reproducible build remain unverified; not strong against competent human players per project README | Strong fallback audit; selective source review |
| [Keschler/cr-bot](https://github.com/Keschler/cr-bot) | Custom deterministic simulator, recurrent PPO, public actor/private critic, legal masks and fidelity workflow documented | Useful design reference for observation boundary and sim-fidelity controls | Author explicitly marks simulator not `training_ready`; CC BY-NC 4.0; Windows build unknown | Documentation-level review; not ready for adoption |
| [Vashistatejas/CR_RLbot](https://github.com/Vashistatejas/CR_RLbot) | Selected `sim.py`, `a2c.py`, `bot.py` source confirms simplified grid simulator and A2C training | Small educational baseline | Simplified dynamics, bundled checkpoint, no reuse license verified, vision path uses external API | Do not reuse without permission; conceptual reference only |
| [Buhlism/CRBot-public](https://github.com/Buhlism/CRBot-public) | Source confirms scripted main brain plus separate live-session DQN path | Perception and scripted-baseline patterns | Not an offline simulator; live game automation; terminal outcome reward deferred in v1 | Not a training environment |
| Gymnasium / PettingZoo alone | Generic interfaces | Standard wrappers and API conventions | No Clash mechanics or transition model supplied | Use only as interface layer |

## crforge source-level API findings

`Schema.java` defines one seat observation, a legality mask and one integer action. On the standard 36x64 routing-cell map, actions use an 18x32 deployment grid: `WAIT + 4 hand slots x 576 tiles + 2 champion ability actions = 2,307`. Mask v2 opens tiles where the command lands without being shifted; the alternate mask opens every tile for a legal slot. The example network factorizes card-slot and tile logits rather than treating placement as a hand-written rule.

`LadderEnv.step` receives both seats' actions each decision. Each command goes through `PlayerCommands`; default decisions advance five 50 ms ticks, while a command runs after 20 ticks. The seat observation is designed around player-visible information, including inferred opponent elixir; the code filters waiting-to-deploy enemies and some hidden health information. The default match reward is sparse `+1/-1/0` at terminal result. The sample PPO optionally adds tower-HP-balance potential shaping.

`python/examples/ppo.py` constructs a fresh feed-forward `Policy`, seeds random generators, uses Adam and implements masked PPO/GAE, evaluation and checkpoints. It supports self-play and random/scripted/wait opponents. It is a minimal example, not a full training framework or verified parameter-count claim. Do not treat it as the team's own model or use its weights to substantiate scratch training.

## Evidence boundary

Project code contains conformance and coverage tasks, but documented reference traces and source tables are held in a private game-data repository. CI has a read-only secret to access it; users can instead opt into game-CDN or local-table input. We did not build, run tests, verify source rights or reproduce the README's match-fidelity/throughput claims. Apache-2.0 applies to code, not automatically to Clash Royale assets or replay traces.

**Recommendation:** continue with crforge only after the team confirms legal access to a compatible game-table source and whether the private reference corpus can be used. Then build on Windows and verify a permitted set of transitions before training. If these conditions fail, assess itzik123/ClashRoyaleAi next. Keep all reported results simulator-specific.