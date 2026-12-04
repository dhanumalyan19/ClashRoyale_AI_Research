# Dataset gap analysis

There are promising replay/action corpora, but ?dataset exists? does not mean it provides the exact training tuple. Static card art supports recognition; videos support frame labeling and replay interpretation; match histories support deck/outcome statistics. None alone automatically supplies tactical state, action timing/placement, next state, and reward.

The most relevant card located is alpha-CR IL_Replay v2, which claims full engine state at each decision and both-player labels. Its license is `other`; treat as unavailable for reuse until terms are clarified. Also verify NPZ schema, transition alignment, game-version drift, and whether engine-extracted observations are the same as pixels available in a real demonstration. Cochon123 replay card explicitly notes missing unit locations and HP over time in raw replay actions.

Before selecting data, create a small audit script that enumerates files, fields, counts, nulls, action encoding, timestamps, terminal outcomes, split boundaries and licensing metadata. Never infer sample totals from a platform size band.


## Structured dataset quality caveat (expanded card review, 2026-12-04)
The alpha-CR IL_Replay v2 card reports **376,781,270** decisions total (strict+relaxed; earlier summary's 328,878,822 omitted the relaxed split and was inaccurate as a total), 12,584,098 card plays and 592,810 hero abilities. It describes 250 ms snapshots with card/slot/tile labels, scalar features, tokenized units and unit-state sidecars. This is unusually close to supervised trajectory data. However, it also states the extracted engine uses a different balance than the historical battles and drifts later in matches: only 5,295 strict + 482 relaxed games are reported as exact outcomes; many differ, and others are cut/undecided with loss weights decaying toward 0.05. Its own card warns this should be treated as a noisy human prior, weighted below exactly reproduced data. Shards total tens of GB (games 47.2 GB; unit-state 41.3 GB; v11 sidecars 2.32 GB), so it does not fit a casual laptop workflow as a full corpus. License remains `other`, an unresolved reuse blocker.

Implication: not ready-made gold-standard transitions. It can bootstrap card/action imitation after license approval and a schema/provenance audit, but should not be treated as verified true state labels for every historical position. Weight by replay validity and use a held-out, current simulator-generated evaluation set.


## License and collection conclusion
The source VanguardX101/IL_Replay reports 252,238 replay rows and 17,836,160 action rows but has no declared license; a public issue explicitly flags the missing rights statement. Its derivative alpha-CR dataset is labeled `other`, also not a clear grant. Cochon123 labels its packaging MIT while explicitly subjecting underlying replay data to Supercell/RoyaleAPI terms. AlphaClash footage uses `game-footage`; chrisrca frame parquet displays MIT while its content is still game imagery. Treat the dataset metadata license and underlying copyrighted footage/replay data as separate questions. No bulk download is justified now.

Direct data collection plan remains: generate `obs, action, next_obs, reward, terminal, seed, ruleset_version` from a selected locally licensed simulator; optionally produce a small, provenance-logged manually annotated replay vision subset only if permitted.
