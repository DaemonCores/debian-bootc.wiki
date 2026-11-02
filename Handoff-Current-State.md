# Handoff — current state

## Where the project stands (2026-10-30)

- **Manifest converted to the variants model** (`fe8ad6a`, mirrored from
 DaemonCores-VE `f88ad30`): ifupdown2 and systemd-timesyncd now live as a
 single `overlay-tree` class entry (`variant-env: PKG`,
 `variant-source: {variant}`, `deb-glob: {variant}_*`) with env-only
 variant entries and `VER_SUFFIX +bootc8` / `+bootc1`; directories renamed
 `ifupdown2postinstall`→`ifupdown2`, `timesyncpostinstall`→
 `systemd-timesyncd`; Makefile, docs and tests realigned (19 entries
 expanded, 57 pytest tests passing, doc lints clean).
- **Documented debts on the shared CI side** (kept in `packages.yml`):
 `deb_helpers.sh` does not re-verify the rewritten version nor the
 EXTRA_EXEC exec bits; `manifest-expand` does not substitute `{variant}`
 inside the `deb-glob` template; from-source packages remain verbatim
 (future `from-source` class).
- **Network/boot contract** settled through the season: ifupdown2-autoconf
 probe hook shipped where dpkg does not conflict, an `After=
 ostree-remount.service` drop-in on networking, serial-logged DHCP probing,
 SSH host keys generated after ostree-remount, `/etc/ssh` created at boot.
- **Docs discipline**: the repository runs its own pre-commit docs gate
 (`.githooks/pre-commit`), docs pages cite exact `packages.yml` lines
 (`b9379e0` fixed the citations after a manifest change), HEALTHCHECK
 citations repaired (`153c13b`).
- The amd64 path is the install target; arm64 stages exist in the pipeline
 but are to be treated as being validated until the matrix is released.

## Open TODO

- Kernel bump → tracked module rebuild and automatic patch-lock
 regeneration (`0db93ab`, `2297f4e`) — keep behaviour green on the next
 upstream kernel jump.
- Backport of the installer-selected kernel-variant model (three
 transverse OCI images, shared tree/config/patchset) from the DaemonCores
 kernel lane — planned, not started.
- The documentation fold-in is DONE (2026-10-29): the former tracked
 `docs/` tree (kronn reference set, audits, tech-debt) now lives in this
 wiki and the repository `docs/` is a direct symlink; page citations were
 re-anchored. Keep claims current in the wiki pages, not elsewhere.

## Invariants (never violate)

- The signature policy statement in the README is contractual for hosts;
 regeneration of the signing key invalidates installed hosts until
 reinstalled or re-pinned.
- Docs citations to `packages.yml` lines must be re-checked in the same
 commit as any manifest edit (line numbers shift).
- No first-boot kernel or package variant switching: the kernel is part
 of the OCI commit; variants are separate images selected at install
 time.

## Impact map

- A `packages.yml` change → docs citations (`docs/*.md` line numbers) and
 the variant-expansion test matrix in `tests/`.
- A change to ifupdown2/systemd-timesyncd packaging → `deb_helpers.sh`
 semantics in DaemonCores-CI and `HELPERS_VER`.
- A Containerfile change → the docs pages quoting it and the image test
 time limits.