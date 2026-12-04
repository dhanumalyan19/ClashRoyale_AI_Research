# Recommended training environment

## Current recommendation

**Use crforge as the first environment to validate, not as an already approved dependency.** A source-level review confirms a useful policy interface and an example PPO loop, which makes it the strongest technical candidate in this pass. Code is Apache-2.0. Adoption is conditional on game-table permissions/access, supported-version fit, Windows build, and independent transition checks.

The decisive catch is that the tables and reference-battle corpus used by crforge CI live in a private data repository. The public source can opt in to downloading tables from the game's CDN or read them from a local copy, but code licensing does not grant rights to those assets. Without access to permitted reference traces, the team cannot reproduce the full conformance evidence. Do not download or train on those game assets until their reuse is cleared.

## Why it fits the training task

At audited commit `7ca718a43757f2a6afddf69fcd02965c37fb0bcf`, `Schema.java` exposes a player-framed observation, legal-action mask, and discrete action: WAIT, four card slots at each 18x32 grid tile, and two ability actions (2,307 total). The vector engine advances both seats and multiple battles together, returns terminal outcome rewards, and offers a Python/JVM bridge plus Gymnasium and PettingZoo wrappers. A minimal PPO example creates a fresh policy and includes Adam, GAE, evaluation, and self-play opponents. These interfaces can support a project-owned randomly initialized model and trainer.

The sample example is not the final project model: it is a feed-forward baseline, has a fixed example deck, and its exact parameter total must be counted from the actual schema. The team should implement and document its own architecture/training setup, preserve random initialization and seeds, and evaluate it against scripted/random baselines and held-out opponents.

## Validation gates before adoption

1. Confirm the hackathon permits an offline simulator result as the gameplay demonstration.
2. Obtain written clarity on the game's data source: access to private project data or permitted local/CDN files, and permission to use, train on, and redistribute derived outputs.
3. Pin the crforge commit, data version and schema/mask versions in every experiment.
4. Windows package-build gate: passed for `:env:installDist` at the audited commit. Gradle 9.9.3 provisioned Temurin Java 21 from the configured Foojay resolver and compiled core/env. Python 3.12.10 meets the declared minimum. This build did not include game tables, execute tests, or simulate a battle; full runtime remains unverified.
5. Run only permission-cleared deterministic conformance cases; compare full trajectory fields where evidence is available, not just win/loss.
6. Benchmark vector throughput on the team laptop with the planned battle count and model. The repository's ~127k steps/s is an author-reported result, not a hardware estimate for this team.
7. Count the actual model parameters, preserve random-init evidence, log seeds/configs, and evaluate against at least a wait/random policy and a scripted baseline.

## Alternatives

- **itzik123/ClashRoyaleAi:** strongest fallback if crforge's game-data gate cannot be cleared. At pinned commit `ec28641b59e08967dca6b9b8c86d10f2f391182e`, selected source confirms recurrent PPO and a static 1,899,992-parameter default model, below the cap. Windows build, engine parity and runtime remain unverified.
- **Keschler/cr-bot:** useful research design reference, but author marks it not training-ready until fidelity gates pass and code is CC BY-NC 4.0.
- **Vashistatejas/CR_RLbot:** small educational A2C simulator with simplified dynamics; no explicit reuse license verified.
- **Custom narrow simulator:** only if candidates fail rights/fidelity gates; label it clearly as simplified and validate its own mechanics before making gameplay claims.

Regardless of environment, report performance only against the tested simulator and opponents. Do not infer live-game competence or use gameplay automation without explicit authorization.
