# Proposed dataset collection strategy

1. **Start offline**: choose a licensed simulator and fixed card subset; generate transitions directly from the environment, storing version/seed, observation, legal action mask, action, next observation, reward, terminal and both player identifiers.
2. **Replay bootstrap**: only use a replay corpus after license clearance. Convert human commands to simulator actions; retain provenance and exclude replay records the simulator cannot faithfully reconstruct.
3. **Vision dataset**: record permitted local replay footage; annotate card slots, elixir, towers, troop/building bounding boxes and team/identity at sampled frames. Split by entire match and player to prevent leakage. Keep raw footage and labels under explicit access controls.
4. **Trajectory quality**: synchronize time, frame and command; label uncertain units as unknown; manually audit representative samples. Add reward only from defined outcomes/dense state deltas, not guessed labels.
5. **Coverage**: balance lanes, card subset, elixir bands, game phase, match outcomes, and actions. Log the data-collection policy to avoid treating biased play as optimal.
6. **Rights**: record source URL, collection date, terms, consent and permitted redistribution; get organizer approval for scraped footage or game automation. Do not redistribute game assets by default.
