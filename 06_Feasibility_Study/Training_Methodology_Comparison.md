# Training methodology comparison

| Method | Data/environment | Benefits | Main issue | Fit |
|---|---|---|---|---|
| Supervised imitation | Labeled decisions; replay state/action | Stable bootstrap; measurable action accuracy | Human actions are noisy; no counterfactuals | Good if structured replay data is licensed and schema valid |
| DQN | Discrete actions, reward simulator, replay buffer | Off-policy reuse | Hybrid/card-conditioned action and partial observability complicate Q; instability | Reasonable for small discrete fixed action space |
| PPO / actor-critic | Batched episodic simulator, masked policy | Natural policy distribution, on-policy stability | Sample hungry; vectorized simulator required | Good fit for factorized action + simulator |
| A2C | Parallel environments | Simple synchronous baseline | Often lower sample efficiency | Baseline if many fast envs |
| Self-play | Two-player resettable simulator | Adapts to own policy | Cycling/instability; opponent diversity and evaluation required | Later phase after competent baseline |
| Hybrid planner + imitation + RL | Simulator/planner and optional replay labels | Guided exploration then adaptation | More engineering and teacher bias | Strongest realistic staged approach |

Recommendation: supervised warm start if valid state-action replay data is cleared; otherwise scripted/planner teacher in a validated narrow simulator. Then PPO with legal-action masks and recurrent/factorized policy; add self-play only after stable baselines. DQN only if action set is very small/discrete. Define reward from terminal win/crown plus bounded tower-HP deltas and penalties for illegal/no-op abuse; evaluate win rate versus fixed scripted/random/planner opponents across seeds and report confidence intervals. Keep parameter count measured from the actual model; a compact MLP/recurrent policy is far below 10M in principle, but no model has been implemented here.
