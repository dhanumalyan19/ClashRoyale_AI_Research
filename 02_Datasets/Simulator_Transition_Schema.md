# Proposed simulator-generated transition schema

**Status:** design only; no data has been generated. This proposal is conditional on written approval of the simulator's game-table source and confirmation that an offline simulation demo is acceptable.

## Goal

Create auditable training records from a permitted simulator run, not from downloaded replay data. Keep the environment's original observation and action encoding so model inputs can be checked against the pinned simulator.

## Dataset-level manifest

Store one manifest per release with:

| Field | Required value |
|---|---|
| `format_version` | Version of this dataset contract |
| `simulator_repo`, `simulator_commit` | Exact source identity |
| `env_schema_version`, `action_mask_version` | Values reported by the environment |
| `game_data_version`, `game_data_sha256` | Table version/hash printed by the simulator |
| `asset_source` | Local path identifier or approved source; never include secrets |
| `permission_record` | Approval reference and allowed uses, or `pending` |
| `decision_interval_ticks`, `command_delay_ticks` | Defaults are 5 and 20 at the audited crforge revision; record actual overrides |
| `action_count` | 2,307 at the audited schema; derive from runtime metadata |
| `reward_definition` | Terminal outcome and any separately named shaping terms |
| `split_policy` | Episode-level train/validation/test rule |
| `collector_version` | Collector code commit and configuration hash |

Do not hardcode vector length or action-mask semantics across schema versions. Read and store them from the simulator metadata at run start.

## Episode metadata

Record `episode_id`, deterministic seed, start/end sim tick, ruleset/data version, both deck IDs, seat-to-policy mapping, opponent type/version, termination reason, terminal result, and split. Keep every episode wholly within one split. Validation/test seeds and opponent configurations must be held out from training.

## Per-decision transition row

Store one row for each controlled seat at each decision:

| Field | Type / meaning |
|---|---|
| `episode_id`, `decision_index`, `decision_tick`, `seat_id` | Stable linkage, order, simulator tick, and player perspective |
| `observation` | Original schema-v4 fixed-width int32 vector, unmodified: header plus up to 200 entity rows, 34 int32 values per row. Save the runtime `SEAT_INTS` length and field-name map. Each seat sees a player-framed, visibility-filtered view. |
| `legal_action_mask` | 2,307 one-byte entries at the audited schema: `1` means legal now. This mask is separate from the observation. Record mask version 2. |
| `requested_action` | Integer action submitted by the policy: `0` is WAIT, the next 2,304 actions encode 4 hand slots x 576 tiles, and the final 2 actions are ability buttons. Use the pinned `Schema.play(...)` / `Schema.ability(...)` encoders rather than duplicating offsets. |
| `action_was_legal` | Whether the mask allowed the submitted action at decision time |
| `next_observation`, `next_legal_action_mask` | Same representation after the environment step |
| `reward_terminal` | Sparse per-seat match reward `+1/-1/0` |
| `terminated`, `truncated` | Separate natural game completion from collector/runtime cutoff |
| `info_json` | Versioned environment info; do not silently promote hidden engine fields into policy inputs |
| `submitted_tick`, `scheduled_execution_tick`, `observed_execution_tick` | Keep command delay explicit when the API/logger supplies these; use null when unavailable |

For two-policy self-play, store one perspective row for each seat and retain the other seat's action as audit metadata. Do not treat both seats as independent episodes. If reward shaping is later used, store each shaping component separately and preserve the unshaped terminal reward.

## File layout and provenance

Use compressed, bounded-size shards with a sidecar JSON manifest containing row/episode counts, schema IDs, byte size, SHA-256, seed range, deck/policy configuration, and collection command. Preserve raw simulator observations; any normalized/model-ready representation belongs in a separately versioned derived dataset. Keep generated logs and permission evidence alongside the release manifest, excluding account credentials and personal data.

## Pilot and acceptance checks

Only after the rights gate passes, collect a small deterministic pilot with a fixed deck against wait/random/scripted opponents. Before scaling, verify:

1. Re-running selected seeds reproduces observations, masks, actions, and outcomes under the same simulator/data hashes.
2. Observation and mask widths remain constant within the declared schema; every saved mask has at least one legal action.
3. Submitted actions, legality, decision ticks, and delayed execution records agree with the environment's documented semantics.
4. Both seats have the correct mirrored perspective; no private opponent hand/elixir is copied into observations.
5. Terminal reward is zero-sum across seats and matches the recorded result; truncations are not mislabeled as wins/losses.
6. Episode-level splits have no seed or replay leakage, and each shard passes checksum and count validation.

The current published replay datasets do not replace this process: their rights are unclear, and alpha-CR has a different-balance replay reconstruction and an `opp_hand_ids` field whose information boundary needs review.

## Source basis

The pinned [`Schema.java`](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/Schema.java) documents schema v4, the int32 header/entity-row layout, player-visible seat frame, mask version 2, and action encoders. Decision timing and terminal outcomes are in [`LadderEnv.java`](https://github.com/voonhous/crforge/blob/7ca718a43757f2a6afddf69fcd02965c37fb0bcf/env/src/main/java/org/crforge/env/LadderEnv.java). These are design inputs, not proof that a dataset run has been performed or approved.
