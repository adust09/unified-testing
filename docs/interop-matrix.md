---
title: "Interop Test Matrix (hs-libp2p Ecosystem)"
last_updated: 2026-11-29
tags:
  - ci
  - interop
  - hs-libp2p
---

# Interop Test Matrix (hs-libp2p Ecosystem)

## Division of roles

The hs-libp2p interop story runs on two tracks:

| Track | Repo | What runs | Cadence |
|---|---|---|---|
| Per-PR fast gate | `adust09/hs-libp2p` | Unit tests plus a minimal per-area interop smoke (compose-based `interop.yml` jobs) | Every PR |
| Full matrix (this repo) | `adust09/unified-testing` | Every existing suite × implementation × version pinned in the suite `images.yaml` files, hs rows included | On demand via workflow_dispatch (manual) |

This division was agreed after surveying `libp2p/test-plans` and the four
major libp2p implementations: hs-libp2p keeps its per-PR gate cheap and this
repository owns the on-demand, full-matrix harness. Nothing in the hs-libp2p
repository is changed by the matrix track.

The matrix runs through
[`.github/workflows/interop-matrix.yml`](../.github/workflows/interop-matrix.yml).
It runs on demand via `workflow_dispatch` (manual; suites selectable, perf
manual-only) — that is the only trigger, nothing is scheduled:

- The `suites` input (default `transport,hole-punch,kad-dht`) selects the
  suites to run over the full `~failing`-filtered matrix; add `perf` to run
  benchmarks, plus optional `force-image-rebuild`, `debug`, and
  `commit-results` inputs.
- Job timeouts keep a stuck matrix from hogging the shared self-hosted runner
  (functional job 360 min; per-suite steps transport 240 / hole-punch 240 /
  kad-dht 120; perf job 360; result publishing 30). Suites run sequentially in
  one job because transport and kad-dht share the `transport-redis` service.
- Results are stored under `results/<date>/<test-pass>/` (results.yaml,
  results.md, LATEST_TEST_RESULTS.md, test-matrix.yaml — YAML/Markdown only,
  no raw logs) and pushed to the default branch with `[skip ci]` bot commits.

Manual examples:

```sh
gh workflow run interop-matrix.yml -f suites="transport,kad-dht"
gh workflow run interop-matrix.yml -f suites="transport,hole-punch,kad-dht,perf"
```

## hs-libp2p image pins

Every suite row pointing at hs-libp2p builds the implementation image
directly from the hs-libp2p repository by Dockerfile path:

| Suite | `images.yaml` entry | hs-libp2p source path |
|---|---|---|
| transport | `transport/images.yaml` → `haskell-v0.1` | `Dockerfile` (repo root) |
| hole-punch | `hole-punch/images.yaml` → `haskell-v0.1` | `interop/hole-punch/Dockerfile` |
| kad-dht | `kad-dht/images.yaml` → `haskell` | `interop/kad-dht-node/Dockerfile` |
| perf | `perf/images.yaml` → `haskell-v0.1` | `interop/perf/Dockerfile` |

Background: the interop image layout (one Dockerfile per role under `interop/`)
and the audit of these cross-repo pins are documented in hs-libp2p#391, which
builds on the interop unification work in hs-libp2p#383 and hs-libp2p#390.
The pinned Dockerfile paths must stay stable in hs-libp2p until the consumers
here are revised. Some older entries in this repository still reference the
former repo name `adust09/libp2p-hs`; GitHub's rename redirect makes those
resolve to `adust09/hs-libp2p`, and new entries use the canonical name.

## Planned intersections (follow-ups)

These pairings are deliberately **not** built yet — a row should only be
added once a suite for it exists in this repository, so implementing them
means porting or writing a suite first:

- **Gossipsub × hs**: hs-libp2p ships a gossipsub test peer
  (`interop/impl/rust/Dockerfile` builds its rust counterpart in the
  hs-libp2p gossipsub job), but this repository has no gossipsub suite,
  so there is nothing to attach a row to.
- **WebRTC / WebRTC-direct transport × hs**: hs-libp2p keeps a
  `interop/transport/WebRTCDockerfile`, but the transport matrix wiring for
  non-browser WebRTC and the hs support level still need validation.
- **Hole-punch hs router image**: `interop/hole-punch/router/Dockerfile`
  (hs-libp2p#391) could replace the shared linux router for hs-specific
  NAT scenarios once the hole-punch harness supports pluggable per-impl
  routers.
- **Pin hygiene**: when merging upstream or bumping hs-libp2p pins, rewrite
  remaining `adust09/libp2p-hs` references to `adust09/hs-libp2p`.
