# Handoff — current state

## Update 2026-11-13 14:03Z — GHSA hold is version-aware: ostree green, bootc cascade under proof

- `2bf51bd` (DaemonCores-CI, 2026-11-13 13:56:19Z, owner) makes `gate_osv`'s
  GHSA hold VERSION-AWARE: an advisory holds only while the candidate stays
  below the highest `patched_versions` it declares; an advisory carrying no
  patched version holds unconditionally; no candidate version keeps the old
  behaviour. Ostree 2026.6 (released 2026-10-30) is above every patched range
  of the five published advisories, so the hold that blocked R-889 is gone —
  no upstream patch was ever needed.
- Proof: scoped run `43438078067` (`only_deb=ostree`, tip `3775023`, actor
  Pikatsuto, 13:56:28Z) concluded **success** at 14:00:51Z: `wave1 (ostree)`
  amd64 `131928768152` + arm64 `131928825299` Build+Upload success, both
  `publish` jobs success, Pages publish success. The APT pool
  (`debs-cache/hashes.json`, 67 keys) now carries `ostree-amd64`,
  `ostree-arm64`, `libcomposefs-amd64`, `libcomposefs-arm64`.
- Therefore the missing dependency behind the bootc cascade is in the pool.
  Scoped proof `43439089249` (`only_deb=bootc`, run_image/iso/update_base/
  rebuild_env=false, inflight=0 checked in the dispatch command) was dispatched
  at 14:03:10Z to clear the last two reds of `43367174658`
  (bootc amd64 `131776542498`, arm64 `131776382641`). Verdict next tick.
- Standing: `build-deb.sh` still passes an empty prior glob to apt instead of
  naming `DEPENDANCE ABSENTE`; that hardening remains an owner decision.

## Update 2026-11-13 07:47 — ostree security hold cascades into bootc; publish flake

- Run `43367174658` (full deb, tip `3775023`) carries 4 failures, of which two
  appeared this tick and are NOT new defects:
  - `wave2 (bootc) / bootc` arm64 (job `131736739277`) exits 100 on
    `E: Unsupported file /tmp/prior/libostree_*.deb given on commandline`.
    The prior pool has no libostree deb because `wave1 (ostree)` is held (see
    below) — a cascade, not a recipe bug.
  - `publish` arm64 (job `131737022408`) fails on transport only:
    `Failed to GetSignedArtifactURL: Unable to make request: ECONNRESET`.
    Do not cancel for this class; retry scoped once the run completes.
- Root cause still open: `gate_ghsa` holds `OSTREE_VER` (2 GHSA advisories
  unpatched on 2026.6, the latest release), the job then dies on
  `OSTREE_VER: unbound variable`, and `build-deb.sh` passes an empty glob to
  apt instead of naming the missing dependency. The fix (export the skip flag;
  `security_gate.sh:279` carries a literal `Bearer ***` so `gate_hold_issue`
  never opens its hold issue) is blocked by the write-guard classifier —
  it needs an explicit owner mandate.

## Update 2026-11-11 21:0x — kernel lane green path + Lint realigned

- The 17 wave0 `cat: kernel-src/kconfig/x86-common.cfg: No such file or
  directory` failures (run 43051394445) were the flat-path remap misses;
  `4b16caa` already fixed them. The SAME run's arm64 lane BUILT to the
  dpkg packaging stage before it was CANCELLED in flight (no build error:
  `context canceled` at 17:40). `43070648719` (tip 4b16caa) was cancelled
  too at ~19:32 with no newer push — with `cancel-in-progress: true` in
  pipeline.yml, EVERY new push kills an in-flight 2h kernel build: do not
  push during a build window, and the policy itself should be revisited
  (a build that dies of a push never gives a verdict).
- The Lint red since 05:14 (`e2476fd`) = yamllint: packages.yml line 213 was
  176 > 160 columns (the BASE_CONFIG guard echo). Fixed `16000c8` (guard
  message shortened, asserts the same path). Verified locally: check-yaml,
  check-py, docs-check all green on the tip.
- Runs in verdict-unknown state: 43051394445 + 43070648719 (both cancelled,
  NOT failures). Single run of proof dispatched on the fixed tip at ~21:0x
  (debs + image, ISO=false — the anaconda ISO path is dead by owner
  arbitration `BootcInstaller GTK4`; the container-live lane is owed).
- bootc-installer: its job in the cancelled runs died in SETUP (2 min), no
  build break — the deb was never rebuilt far enough to fail; nothing in
  these commits touched the bootc-installer recipe. The ruff findings ON
  bootc-installer-src files (5 modules, docstring/ANN only) are pre-existing
  lint debt that the lint scope of `make check` does NOT include — a
  separate cleanup lane, not this gate.

## Update 2026-11-03 15:30 — the engine is the single kernel-data store (owner complement 15:0x)

- `35f4d6d` + follow-ups: the bootc lane consumes ALL kernel data from the
  engine export — `${CI_KERNEL_SHARED}` /config, /modules/<overlay,
  arch>/, /pages/{4k,16k}, /patches-shared.yml, /kconfig-shared/. This
  repository defines NO kernel data dir anymore (workflows/bootc-debs-builder/
  kernel/ removed with git rm); sources: lists dropped for the kernel entries
  (hash via the engine shared term). Wiki citations re-anchored to
  `debian-bootc workflows/bootc-debs-builder/kernel-src/...` (the 11-03 engine-store state is superseded by the owner 11-11 move).
- Engine side: `128d4d0` (patch+kconfig) and `6196ae2` (config, modules
  overlays incl. the new SoC families, pages) hold the data.
- The VE lane keeps its one allowance: local kernel-pve/kconfig sur-rides
  (DaemonCores-VE `654c8fb`).

