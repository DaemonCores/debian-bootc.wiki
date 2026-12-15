# Handoff — file map

- `Containerfile` (9.3K), `Containerfile.base`, `Containerfile.iso`,
 `Containerfile.bib` — the image recipes (base, iso, bib). NOTE: no
 `Containerfile.nvidia` (retired 2026-11-03, see [nvidia-image](nvidia-image)).
- `Containerfile.lxc` — the kernel-less LXC guest recipe, `FROM` the base
 (CI tag `lxc`); see [building](building).
- `packages.yml` (`config.yml` + variants expansion) — the house deb
 manifest: one overlay-tree class for ifupdown2 +
 systemd-timesyncd, per-variant env entries, `+bootcN` suffix.
- `workflows/` — thin callers to the DaemonCores-CI reusable pipeline.
- `src/` — `basepostinstall` (shared scripts), `buildisopreinstall`
 (gen-recipe), postinstall payload (ostreelayout, signaturepolicy,
 autoupdate command).
- `tests/` — pytest suites (boot/reboot SSH timeouts, variant matrix).
- `.githooks/pre-commit` — the docs gate; `.git/hooks/commit-msg` —
 attribution guard; the doc-sync pair sits beside them.
- `docs/` — symlink to this wiki (`../debian-bootc.wiki`): the handoff
 pages, the reference set, the audits and the tech-debt record live here;
 no separate tracked docs tree remains.
- `Makefile` — build/test/lint entrypoints.

## Sister repositories

- `DaemonCores-VE` — builds on this base image; owns the PVE packaging.
- `DaemonCores-CI` — owns the reusable workflows and deb helpers this
 repository builds through.