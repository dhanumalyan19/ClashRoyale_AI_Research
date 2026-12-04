# Clash Royale mechanics relevant to an agent

The game is a real-time, two-player lane-based tower battle. Public product descriptions and standard rules describe a King Tower and two Princess Towers per side, an eight-card deck with a four-card hand/cycle, elixir as a regenerating deployment resource, troops/buildings/spells, crown-based victory and timed regulation/overtime. Exact current values and exceptions (elixir rates/caps, match durations, balance stats, deployment zones, special modes) are version- and mode-sensitive; verify against current official in-game documentation and do not hard-code stale wiki values. Official API: https://developer.clashroyale.com/ is for public game data, not assumed live control/state.

Mechanics needed for a simulator: legal deployment geometry; troop movement/target selection; collision/pathing; attack cooldown/range; projectile/spell areas; building lifetime/targeting; tower activation/targeting; elixir clock; card cycle; sudden-death/overtime and terminal condition. Candidate simulator coverage is UNKNOWN until source inspection. Distinguish observed facts from simulator-specific implementation.


## Current official elixir schedule and automation boundary
Supercell Support currently documents standard-mode elixir multipliers as minute 1 x1, minute 2 x1, minute 3 x2, overtime minute 4 x2, minute 5 x3; it cautions that event/mode rules can differ: https://support.supercell.com/clash-royale/en/articles/elixir.html . This is more authoritative/current than older papers or copied simulator constants.

Supercell Terms of Service prohibit bots and automation software, and the Safe and Fair Play page categorizes gameplay automation scripts as bots with account-ban consequences: https://supercell.com/en/terms-of-service/ and https://supercell.com/en/safe-and-fair-play/ . For this project, use an offline simulator or permitted replay analysis; do not automate a live account unless organizers and Supercell provide explicit authorization. This boundary affects the demonstration plan, not the offline research environment.

The 2019 paper's four-minute match, equal decks, 50Hz simulation and update cadence are historical experiment assumptions, not current rules. Simulator behavior must be version-labeled.
