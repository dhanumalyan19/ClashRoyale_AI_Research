# Promising repositories

1. **[voonhous/crforge](https://github.com/voonhous/crforge)** - first audit target: Apache-2.0 code, documented vectorized RL environment, and claimed tick-level replay conformance. Game-table provenance/rights, source fidelity, supported content, and Windows build are unresolved.
2. **[Keschler/cr-bot](https://github.com/Keschler/cr-bot)** - strongest documented custom RL design (recurrent PPO, public actor/private critic, legal masks, fidelity gates), but explicitly not training-ready and licensed CC BY-NC 4.0.
3. **[itzik123/ClashRoyaleAi](https://github.com/itzik123/ClashRoyaleAi)** - pinned selective-source audit confirms recurrent PPO and a 1,899,992-parameter default model; simulator parity and native build remain open.
4. **[Buhlism/CRBot-public](https://github.com/Buhlism/CRBot-public)** - MIT code reference for perception/scripted baseline and a separate DQN path; not an offline simulator.
5. **[Vashistatejas/CR_RLbot](https://github.com/Vashistatejas/CR_RLbot)** - educational simplified grid simulator with actual A2C; reuse license is not verified.

These are research leads, not certified environments. Do not reuse pretrained weights as evidence of the required scratch training. Pin commits, verify licenses and ask organizers about live-game automation before using any controller. Selective source files were captured for itzik123 and Vashistatejas; the itzik source audit is pinned, but no full repository clone was downloaded.

## Evidence boundary

Detailed per-project dossiers are in `Repository_Analysis/`. The selective code snapshots are under `Important_Source_Code/`. crforge has a pinned source-level audit; Keschler remains documentation-level. No candidate has passed a local build and parity check.
