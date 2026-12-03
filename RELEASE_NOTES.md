# CrowdSec v1.8.2 — ReadyStack release `v1.8.2-CE-ubuntu24.04-r8`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/crowdsec:v1.8.2-CE-ubuntu24.04-r8` (linux/amd64). Index digest `sha256:e433854df42fb977fd40bc23321cf161bb78742fc8d8ea503a4b58ed7dafc096` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:2ec766bcd5a608ed1ac810e5b8b66a1034e2c319d5a4d632d60c846daba9249b` [`TARGET_DIGEST.txt`].
- **Upstream:** CrowdSec v1.8.2 built from source at `v1.8.2` of https://github.com/crowdsecurity/crowdsec — upstream notes: https://github.com/crowdsecurity/crowdsec/releases/tag/v1.8.2 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `crowdsec`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.8.2-CE-ubuntu24.04-r7`.

## What changed in this release

- Upstream version unchanged (v1.8.2); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.58.0`)
  - `golang.org/x/net` raised from upstream's `v0.61.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.84.0` (shipped: `v1.84.0`)
  - `github.com/getkin/kin-openapi` at least `v0.149.0`: not raised, upstream already pins `v0.151.0` (shipped: `v0.151.0`)
  - `golang.org/x/mod` at least `v0.40.0`: not raised, upstream already pins `v0.42.0` (shipped: `v0.42.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.20.1` to at least `v1.20.2` (shipped: `v1.20.2`)
- CrowdSec v1.8.2 is unchanged from the release this supersedes (v1.8.2-CE-ubuntu24.04-r7); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after v1.8.2-CE-ubuntu24.04-r7 was built on sha256:9c7f200c07e3…. Settings, ports and data volumes are those of v1.8.2-CE-ubuntu24.04-r7: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `crowdsec` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/crowdsec:v1.8.2-CE-ubuntu24.04-r8` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The Local API on port 8080 and metrics on port 6060 are plain HTTP without TLS; bouncer API keys and machine passwords cross the network in clear text. Keep both ports on a private network or put a TLS proxy in front of 8080.
- **Before exposing this service:** /metrics on port 6060 answers without credentials and names your machines and bouncers; do not publish it on a public interface.
- **Before exposing this service:** Agents that register over the network stay pending until you validate them (cscli machines validate); never validate a machine you do not recognise.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:2ec766bcd5a608ed1ac810e5b8b66a1034e2c319d5a4d632d60c846daba9249b`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /health` (200), `GET /metrics` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-crowdsec-f227617c9a`] (carried from `v1.8.1-CE-ubuntu24.04-r2`, recorded there as `RSD-crowdsec-4b36b64f26`)
- **medium** (upstream): Unauthenticated /metrics on port 6060 by default [`RSD-crowdsec-d2813ff493`]

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/crowdsec:v1.8.2-CE-ubuntu24.04-r8
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

