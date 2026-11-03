# Handoff — current state

## Update 2026-11-03 15:30 — the engine is the single kernel-data store (owner complement 15:0x)

- `35f4d6d` + follow-ups: the bootc lane consumes ALL kernel data from the
  engine export — `${CI_KERNEL_SHARED}` /config, /modules/<overlay,
  arch>/, /pages/{4k,16k}, /patches-shared.yml, /kconfig-shared/. This
  repository defines NO kernel data dir anymore (workflows/bootc-debs-builder/
  kernel/ removed with git rm); sources: lists dropped for the kernel entries
  (hash via the engine shared term). Wiki citations re-anchored to
  `.ci/build-deb/kernel-shared/...` (the Makefile-fetched engine clone).
- Engine side: `128d4d0` (patch+kconfig) and `6196ae2` (config, modules
  overlays incl. the new SoC families, pages) hold the data.
- The VE lane keeps its one allowance: local kernel-pve/kconfig sur-rides
  (DaemonCores-VE `654c8fb`).

