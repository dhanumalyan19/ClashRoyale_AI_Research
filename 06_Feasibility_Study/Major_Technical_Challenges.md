# Major technical challenges

1. Reliable observation extraction: cards/elixir are HUD; troop identity/position can be occluded and fleeting.
2. Dataset mismatch: many public data sources are replay/video/outcomes, not complete synchronized transitions.
3. Simulator fidelity: small errors in timing, pathing, targeting and card balance can invalidate learned tactics.
4. Action design: card, timing and placement must respect affordability/legal zones.
5. Partial observability: opponent hand/elixir and intentions may be hidden.
6. RL sample efficiency: self-play requires many complete games and can exploit simulator bugs.
7. Sim-to-real: emulator coordinates, latency, visual errors, game updates and terms/anti-cheat constraints.
8. Evaluation: avoid cherry-picking; use held-out seeds/opponents, sufficient matches and confidence intervals.
