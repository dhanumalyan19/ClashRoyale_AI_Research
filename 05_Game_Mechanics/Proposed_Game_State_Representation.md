# Proposed game-state representation

For simulator learning use structured observations: normalized remaining time and elixir; friendly/enemy tower HP and alive/active bits; each friendly/enemy unit as a token with type embedding, side, x/y, HP fraction, target/cooldown/status and building lifetime; current four card IDs/costs plus known cycle information; recent own/opponent actions; legal deployment mask. Include arena orientation and lane-relative coordinates. Use padding + masks for variable unit counts.

For screen-only demonstration, this state is latent: vision must estimate entity boxes/centers, team, identity, HUD, cards and uncertainty. Keep confidence/unknown flags and temporal tracking. Do not claim screen detection supplies hidden opponent hand/elixir exactly.
