# Optimization figures (P-486 .. P-508)

The tables the owner asked for (P-503, P-504, P-505), with every lever's
current state: **MEASURED** = taken from a real run, release artifact or
registry manifest; **ESTIMATED** = derived from measured inputs; **UNMEASURED**
= no data yet. Figures taken 2026-11-04.

## 1. Multi-OCI inventory and deduplication (storage)

Compressed layer bytes read from the ghcr registry manifests of the CURRENT
tag set (blob digests identical ⇒ identical bytes):

| Tag | Compressed size | Layers | Notes |
|---|---|---|---|
| `latest_amd64` | 1172.3 MB | 14 | generic amd64 (x64v1) |
| `latest_arm64` | 839.3 MB | 12 | generic arm64 (16k pages) |
| `latest-4k_arm64` | 846.9 MB | 14 | arm64 4k-page kernels |
| `nvidia_amd64` | 1495.7 MB | 16 | open NVIDIA modules + userspace deps |
| `iso_amd64` | 1318.2 MB | 22 | installer live env |
| `iso_arm64` | 984.5 MB | 20 | installer live env |
| `bib_amd64` / `bib_arm64` | 275.8 / 257.2 MB | 8 | bootc-image-builder tool |
| `buildenv-amd64` / `buildenv-arm64` | 694.4 / 645.4 MB | 2 | deb-builder host image |

**Multi-OCI share (measured):** the amd64 line is fully layered —
`nvidia_amd64` shares 1172.3 MB (78 % of its bytes) and `iso_amd64` shares
1172.3 MB (89 %) with `latest_amd64`. On arm64, `iso_arm64` shares 100 % of
`latest_arm64`, while `latest-4k_arm64` shares only 52.4 MB (6 %): the 4k-page
kernel deb is a genuinely different package, so only the base rootfs layers are
shared. The build tooling shares almost nothing (8 % with `buildenv-*`).

**Storage cost of the multi-OCI layout (measured across the 10 live tags):**
naive sum = 8529.7 MB, unique blob bytes = 5188.9 MB ⇒ **the layer dedupe
already saves 3.3 GB (39 %)** of what a naive per-tag storage would cost.
Duplicating `latest` instead of a variant is the biggest lever: the flavour
twins (x64v2/v3/v4, armv8.0/8.2-lse/9-sve2) do not exist in the registry yet
(484 tags total, of which ~370 are cosign `.sig` signature blobs, 0 bytes of
image payload).

## 2. ISO sizes (release artifacts, MEASURED)

| Artifact | Size | Note |
|---|---|---|
| amd64 installer ISO | 2.19 GiB (1 992 294 400 + 364 281 856 B) | split in two parts: the 2 GiB GitHub release asset cap |
| arm64 installer ISO | 1 746 190 336 B (1.63 GiB) | single part |
| online ISO (net-install, legacy path) | 1 192 296 448 B (1.11 GiB) | offline payload dropped |

## 3. Kernel debs (7.2.15, published on the APT repo, MEASURED)

| Deb | Size |
|---|---|
| linux-image-common (amd64, x64v1) | 23.7 MB |
| linux-image-common-x64v2 / v3 / v4 | 23.6 / 23.7 / 23.7 MB |
| linux-image-common (arm64 16k) | 35.5 MB |
| linux-image-common-16k (arm64 4k) | 34.5 MB |
| linux-image-common-armv8.0 / 8.2-lse / 9-sve2 | 35.5 MB each |
| linux-modules-nvidia (amd64) | 9.2 MB |
| linux-modules-<device> (arm64), 9 boards | ~0.1 MB each |
| gpu-gaming / gpu-ia (amd64) | 8.3 / 6.6 MB |

**Kernel count (P-493, answered):** debian-bootc builds **9 kernel packages**,
not 2: amd64 x64v1..v4 (4), arm64 16k + 4k (2 — the page size cannot be merged,
`CONFIG_ARM64_4K_PAGES` is compile-time), arm flavours v8.0 / v8.2-LSE /
v9-SVE2 (3). The device `linux-modules-*` packages (9) are modules-only trees
built against the 16k kernel; they do not add kernels.

## 4. CI time (job durations from the run API, MEASURED)

| Run | Date | What it rebuilt | Wall clock | Notable job times |
|---|---|---|---|---|
| 41835966337 | 2026-11-04 | full kernel rebuild (7.2.15, 70 jobs) | **75.4 min** (316.5 min cumulated) | arm64 `linux-image-16k` 36.4 min, amd64 `linux-image` 21.5 min, 9 arm64 device-modules jobs 12.3–23.2 min, image-build jobs up to 28.1 min |
| 41818068561 | 2026-11-04 | same commit set after a deb-cache seed — every deb reused (74 jobs) | **39.7 min** (99.8 min cumulated) | kernel jobs 1.0–1.9 min (0.4 % of a fresh build), image-build jobs 17.7/28.1 min |
| 41832613221 | 2026-11-04 | push that changes no deb input — the deb waves are skipped entirely (17 jobs) | **15.6 min** | only the image builds ran (13.6 + 8.6 min); the L7 target "below 15 min on a no-change push" is measured at the threshold |

Baseline for comparison (run 41129742013, before the nosign-twin removal and
ccache): 64 min wall, ~290 min cumulated with twins (see
`DaemonCores-CI OPTIMIZATION.md`).

**ccache (L2, measured):** local cold 142 s → warm 10 s (2 126/2 126 second-pass
hits, 83 MB cache, 16 cores); in CI the reused-deb kernel jobs run in ~60–110 s
against 21.5–36.4 min fresh.

## 5. xz re-compression (P-490, P-500 — measured on the real published layers)

The three heaviest gzip layers of `latest_amd64` were re-compressed with
`xz -9e -T8` from the registry blobs on 2026-11-04:

| Layer | gzip (served) | xz -9e | Gain | Recompress (8 threads) |
|---|---|---|---|---|
| packages/kernel layer (sha256:c6e97bc…) | 476.6 MB | 239.1 MB | **−49.8 %** | 108 s |
| rootfs overlay (sha256:8c59913…) | 287.8 MB | 168.1 MB | **−41.6 %** | 77 s |
| base layer (sha256:d4db519…) | 272.0 MB | 153.2 MB | **−43.7 %** | 94 s |

Extrapolated to `latest_amd64`'s 1172.3 MB compressed: about **700 MB xz**
(−40 %, ESTIMATED from the three measurements), i.e. ~470 MB saved per
download-unique image. Trade-off MEASURED: re-compression costs 77–108 s of
build CPU (user time ~64 s/272 MB of gz) per layer, and xz decompression runs
on every pull (memory cost of the dictionary grows). The build already chose
gzip layer media (`application/vnd.docker.image.rootfs.diff.tar.gzip` on the
2026-11-04 manifests); switching a layer's media type invalidates its digest —
the layer cache keys break once per conversion, then dedupe resumes on the new
digests.

**Cumulated estimate (P-500, ESTIMATED on measured inputs):** xz everywhere
(−40 % storage) + the no-change push path already at 15.6 min wall + the
deb-level conditional rebuild (22/28 jobs reuse) + ccache on kernels. The
remaining big CI lever is the kernel-layer ARG in the image builds (the image
jobs still run 13–28 min when a kernel deb changes).

## 6. What is still not measured

- ccache hit rate ACROSS kernel releases and between the image and device
  modules configs — the CI `ccache statistics` step prints it on the first
  kernel rebuild after this page.
- The max-xz figures are per-layer; a manifest-level conversion of the whole
  published set (all tags, one sweep) has not been run.
- zstd layer compression (the ghcr default for pushes) has not been compared
  against gzip on these layers.