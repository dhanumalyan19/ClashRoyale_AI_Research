# Proposed dataset collection strategy

1. **Start offline**: choose a licensed simulator and fixed card subset; generate transitions directly from the environment, storing version/seed, observation, legal action mask, action, next observation, reward, terminal and both player identifiers.
2. **Replay bootstrap**: only use a replay corpus after license clearance. Convert human commands to simulator actions; retain provenance and exclude replay records the simulator cannot faithfully reconstruct.
3. **Vision dataset**: record permitted local replay footage; annotate card slots, elixir, towers, troop/building bounding boxes and team/identity at sampled frames. Split by entire match and player to prevent leakage. Keep raw footage and labels under explicit access controls.
4. **Trajectory quality**: synchronize time, frame and command; label uncertain units as unknown; manually audit representative samples. Add reward only from defined outcomes/dense state deltas, not guessed labels.
5. **Coverage**: balance lanes, card subset, elixir bands, game phase, match outcomes, and actions. Log the data-collection policy to avoid treating biased play as optimal.
6. **Rights**: record source URL, collection date, terms, consent and permitted redistribution; get organizer approval for scraped footage or game automation. Do not redistribute game assets by default.

## Decision from the dataset audit

Do not select alpha-CR IL_Replay v2 as a current training input. Its card gives a useful schema and publisher-side quality summary, but the license is `other`, the upstream replay source has no declared reuse grant, and full materialization exceeds this laptop's practical storage/RAM budget. The card also reports balance drift and exposes `opp_hand_ids` without enough detail to confirm the policy's information boundary. Reconsider only after written rights clearance, review of the exporter/input code, and a small permission-cleared sample audit. For now, prefer transitions generated in a simulator whose code and data rights are cleared; keep replay assets as research references only.

For a permitted crforge run, use the proposed [simulator transition schema](Simulator_Transition_Schema.md). It preserves raw observations, action masks, timing, terminal rewards, seeds, simulator/data hashes, and permission provenance. Collection remains unstarted until the game-table source and offline-demo use are cleared.
