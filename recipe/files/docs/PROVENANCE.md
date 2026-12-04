# Provenance — CrowdSec (`v1.8.2-CE-ubuntu24.04-r9`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/crowdsecurity/crowdsec
- Revision built: `v1.8.2` (commit `3d369d64eb3e9ba770ed39aedc83ffd3170aef4c`)
- Source tree: `4ca9779ee0d54141de4f965230df7ff5791cc3f937a66c6ecc4e202894ca870f` over 1795 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796335224` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/crowdsec:v1.8.2-CE-ubuntu24.04-r9` — index digest `sha256:53c3cdc0d66c028402001deff9db38e05b0a78d3afd634ed7ee4d7cebb3da4e0` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:1e2e157a8166a6864ecce4850d849899f0bcb14abc6e958b8ad3194cf0b951ba` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/crowdsec:v1.8.2-CE-ubuntu24.04-r9`

## Pinned inputs, and why

- 36 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 17, pins in the kit's dockerfiles 9, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-crowdsec-v1.8.2-CE-ubuntu24.04-r9.trail.json`, published beside this archive and signed with the release key (`ReadyStack-crowdsec-v1.8.2-CE-ubuntu24.04-r9.trail.json.sigstore`), and readable at https://readystack.dev/products/crowdsec/trail/v1.8.2-CE-ubuntu24.04-r9.

