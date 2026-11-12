# Handoff — current state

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

