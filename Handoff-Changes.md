## 2026-12-15 — Containerfile.lxc read at its commit: what the recipe actually runs (#tk-668240)

- The recipe is committed as `3579f3b` (2026-12-15 21:44:17 +0100, parent
  `ffebd3a`, the merge of PR #156), 73 lines, git blob `31e37f04…`, sha256
  `b2bc69c4…`. `feature/tk-12848d-lxc-image` is still unpushed:
  `git ls-remote origin 'refs/heads/*lxc*'` prints nothing.
- `ARG BASE_IMAGE` defaults to `localhost/debian-bootc-base:latest`; the CI
  passes its own base build, so that default only serves a local build.
- The order matters: the bootc install socle is purged and autoremoved first,
  then the guest set is installed with `--no-install-recommends` (`adduser
  sudo locales less nano iproute2 curl dbus openssh-server`). `iproute2` is
  named again on purpose — the autoremove took it out with the bootc stack.
- It then copies `src/debianpostinstall` and `src/basepostinstall` and runs
  `ostree-layout` — the same `/home`, `/root`, `/mnt`, `/srv`, `/opt`
  symlinks into `/var` as the machine image — and removes
  `/etc/ssh/ssh_host_*`, so no host key is baked into the image.
- `HEALTHCHECK NONE` ("a container guest has no runtime healthcheck either");
  the `IMAGE_VERSION` and `IMAGE_CREATED` labels are stamped after every
  content layer, defaulting to `unversioned` and `2026-10-30T00:00:00Z`.
- Live state unchanged at this pass: the test image is still
  `localhost/lxc-purge-test:t` (`32eb3a013c41`, 9 h old, predates the
  commit); DaemonCores-CI `origin/main` (`c2f1ac5`) has no `lxc` under
  `scripts/image-ci/` (grep returns nothing); the main checkout still carries
  no `Containerfile.lxc`. Pushing the branch, and this wiki branch, stays the
  owner's act.

## 2026-12-15 — the wiki maps name the LXC recipe; its blob id corrected (#tk-668240)

- `Containerfile.lxc` was missing from the wiki's own maps: `Handoff-File-Map.md`
  listed the recipes base/iso/bib, and the `repo-map.md` tree listed base, image
  and iso. A reader landing there could not see the new root recipe; both pages
  now name it. Additive edits only, nothing removed.
- Correction to the previous entry: `b2bc69c4…` is the **sha256** of
  `Containerfile.lxc`, not its git blob id. The blob is `31e37f04…`
  (`git rev-parse 3579f3b:Containerfile.lxc` in the fresh clone), and the
  sha256 is `b2bc69c4…` on both sides — the committed blob
  (`git show 3579f3b:Containerfile.lxc | sha256sum`) and the untracked file of
  `/home/gabriel/.cache/debian-bootc-lxc` — so the bytes are identical.
- State unchanged at this pass: the test image `localhost/lxc-purge-test:t` is
  still the 2026-12-15 12:53 UTC build (id `32eb3a013c41`, predates `3579f3b`);
  `feature/tk-12848d-lxc-image` is still unpushed; the boot-test skip of the
  `lxc` tag is still only on DaemonCores-CI
  `fix/tk-be0319-boot-test-skip-lxc` (origin/main `c2f1ac5`).

## 2026-12-15 — Containerfile.lxc: a kernel-less guest image (#tk-12848d)

- New root `Containerfile.lxc` builds the Debian trixie userspace for a
  container guest (Proxmox LXC, pvect-ostree stack) `FROM` the shared
  `Containerfile.base`: it purges the bootc install socle (bootc, parted,
  fdisk, dosfstools, cryptsetup, systemd-cryptsetup, kpartx, mdadm) with its
  autoremove dependencies and installs only the guest set (login and
  administration basics). No kernel, firmware, microcode, GRUB/bootupd,
  wireless, GPU user-space or dracut: the host owns them.
- Measured 410 MB against 3.4 GB for the machine image (`podman run du -smx /`
  on a local build from `localhost/debian-bootc-base`).
- The CI discovers it like every `Containerfile*` at the repo root (tag
  lxc) and builds it on the cached base layers; it has no kernel, so its tag
  is in the boot-test skip list. `building.md` documents it.
- Correction (verified 2026-12-15): the file is committed as debian-bootc
  `3579f3b` on `feature/tk-12848d-lxc-image` (not pushed; the main checkout
  carries no `Containerfile.lxc`). Remeasured 410 MB for the guest image
  (`podman run --rm --entrypoint sh localhost/lxc-purge-test:t -c 'du -smx /'`)
  against 3824 MB for the local machine image
  `localhost/debian-bootc-fix:amd64` (same command); the published `:latest`
  tag is 3.72 GB (`podman images`), so the 3.4 GB figure above was not
  reproduced. The boot-test skip is DaemonCores-CI `e210436` (branch
  `fix/tk-be0319-boot-test-skip-lxc`), not yet on CI main (`origin/main`
  `c2f1ac5`, default list `iso bib`): until it merges, the `lxc` tag goes
  through the boot test.

- Correction (verified 2026-12-15, docs pass): `Containerfile.lxc` is not
  committed yet. Commit `3579f3b` cited above exists in no debian-bootc
  object database (`git cat-file -t 3579f3b` -> "Not a valid object name"
  in the main checkout and in the `debian-bootc-lxc`,
  `debian-bootc-tk-e8099b` and `debian-bootc-template` trees). The file is
  untracked (`?? Containerfile.lxc`) in the worktree
  `/home/gabriel/.cache/debian-bootc-lxc` on branch
  `feature/tk-12848d-lxc-image` (tip `53a3892` at verification time; its
  tree carries no `Containerfile.lxc`). Its purge list still matches this
  entry (bootc, parted, fdisk, dosfstools, cryptsetup, systemd-cryptsetup,
  kpartx, mdadm). The 410 MB figure comes from the earlier measurement
  of this lane (`podman run --rm --entrypoint sh
  localhost/lxc-purge-test:t -c 'du -smx /'`); that test image is gone
  from the local store, so it was not re-run in this pass.
  The CI side is real: DaemonCores-CI `e210436` exists as a commit on branch
  `fix/tk-be0319-boot-test-skip-lxc` and is absent from `origin/main`
  (`c2f1ac5`).
- Correction to the correction (2026-12-15, main session): `3579f3b`
  DOES exist. It is in the clone `/home/gabriel/.cache/debian-bootc-fresh`
  on `feature/tk-12848d-lxc-image` (`git cat-file -t 3579f3b` -> commit;
  `git show --stat 3579f3b` -> `Containerfile.lxc | 73 +`). It is missing
  from the main checkout and from each other worktree because the branch was
  never pushed nor fetched there; `/home/gabriel/.cache/debian-bootc-lxc`
  is a separate checkout of the same branch name (tip `53a3892`) where the
  file is untracked. Until the push, cite the clone path.
- Live state (docs bump, 2026-12-15): the test image
  `localhost/lxc-purge-test:t` is back in the local store (id `32eb3a013c41`,
  built 2026-12-15 12:53 UTC), so the 410 MB figure is now measured, not
  recalled: `podman run --rm --entrypoint sh localhost/lxc-purge-test:t -c
  'du -smx /'` -> `410 /`. The same container shows the purge list applied:
  `dpkg -l bootc parted fdisk dosfstools cryptsetup systemd-cryptsetup kpartx
  mdadm` -> fdisk, cryptsetup, kpartx and mdadm "no packages found";
  dosfstools, parted and systemd-cryptsetup at status `un` (purged); no
  `/usr/lib/modules`; Debian 13 (trixie), 210 packages. The image predates
  commit `3579f3b` (21:44 +0100) by about eight hours, so it is a test build
  of the same recipe, not a build of that commit.
- The commit is still unpushed: `git -C
  /home/gabriel/.cache/debian-bootc-fresh ls-remote origin
  'refs/heads/feature/tk-12848d-lxc-image'` prints nothing, and that
  branch's `Containerfile.lxc` blob hashes to `b2bc69c4…` -- the same bytes as
  the untracked file in `/home/gabriel/.cache/debian-bootc-lxc`.

## 2026-11-09 — the generic baseline kernels are deleted; kernels = the profile estate only

- Owner order (05/11, corrected twice then re-called 18:2x / 18:3x / 18:4x):
  the `linux-image` generic baseline (its 8 variants: plain x64v1, -x64v2..v4,
  the 3 arm flavours, -16k) is DELETED from the deb manifest — the kernels are
  ONLY `linux-image-profile` (ia + vm × 7 flavours, **x64v4 included**); no
  separate page-size entry anywhere.
- Page size = PER ARCHITECTURE, never per device (owner 18:3x, corrected 18:4x):
  the entry-level default `KERNEL_PAGES: "16k"` on EVERY profile including
  amd64; the 4k is only the AUTOMATIC fallback of the arch that cannot carry
  the 16 KB granule (armv8.0 / Cortex-A53 class, TGran16 absent) declared by
  those variants; x86_64 mainline exposes no 16 KB base page at all
  (PAGE_SHIFT 12 fixed, the pages/* overlays are the arm64 ARM64_*_PAGES
  Kconfig choice) so its fallback is architectural and documented. The build
  gates proof the page size off the final `.config` (arm64: 16k on
  armv8.2-lse/armv9-sve2, 4k on armv8.0). Device names (rpi3/rpi5/…) never
  appear in a kernel entry — they live only in `kernel-src/modules/embeded/`.
- Headers republish: the profile class is now the ONLY headers publisher —
  one linux-headers deb per (profile, flavour), repacked under the
  `linux-headers-<profile>-<KVER>` name (the plain release string is shared
  across the profiles of a flavour, so unsuffixed names would collide in the
  pool at different bytes — the run-41794169405 class of failure). The
  Module.symvers + .config build tree already ships inside the kernel deb.
- Module Depends re-anchored to the PROFILE releases: the profile kernel
  Provides `linux-image-<KVER> (= <kernel version>)` (versioned virtual);
  `linux-modules-arm-device`, `linux-modules-nvidia` and the gpu sets
  Depends/seed accordingly. The arm devices pick their kernel BY ARCH CLASS:
  A53/A72-class devices → armv8.0 (4k), A76-class (Pi 5, RK3588) →
  armv8.2-lse (16k); RK356x rides armv8.0 (its A55 has no 16 KB granule).
- The GPU module sets got their FULL FLAVOUR MATRIX (the V4 missing lane,
  5th owner demand): gpu-ia / gpu-gaming × x64v1..v4 (each Replaces/Depends
  the exact profile kernel deb `daemoncores-kernel-ia-<KVER>`), the
  loader-policy debs gpu-<set>-nvidia-<flav>, and gpu-userspace gained the
  x64v4 builds (gaming-x64v4, ia-x64v4). `linux-modules-nvidia` pairs per
  flavour seed the IA-profile kernel and Depends the versioned virtual — one
  pair installs under EITHER profile (the nvidia-pve pairing lives there:
  same debs, no separate -pve lane). `zfs-module-pve` already carried x64v4.
- Consumer: gpu-set-stage resolves the base base kernel's flavour (podman:
  in-container `dpkg-query`; apt2ostree: `ostree ls ... /usr/lib/modules`)
  and installs the flavour-suffixed set deb.
- Tests: `make test` = 171 passed + manifest diags + ruff/docs-check green;
  manifest expansion audited: 47 amd64 / 28 arm64 resolvable debs, zero
  missing dep, kernels = linux-image-profile only.

## 2026-11-04 — recipe.json: static template only, catalog generated (P-196b)

- The tracked `src/buildisopreinstall/etc/bootc-installer/recipe.json` kept a
  hardcoded image catalog (top-level `imgref` + one entry per arch) beside
  `gen-recipe.py`, which generates exactly that data from the Containerfiles
  in both consumers (the `Containerfile.iso` RUN and the bootc-installer deb
  build). The hardcoded block is REMOVED: the tracked file is the static
  template (branding, tour, steps, `live_image_selection`) and ships an empty
  `images` list until a consumer generates the catalog from the Containerfiles
  it is programmed to build — the ISO build path (`Containerfile.iso`) was
  already the writer; no consumer change needed.
- Gate: `test_gen_recipe.py::test_tracked_recipe_is_a_static_template_only`
  (empty catalog, no `imgref` key, static fields present) pins the rule.
- Kernel-parity test re-pin (pre-existing red from the engine's bore dormancy,
  CI `8abd067`): `CONFIG_SCHED_BORE` is expected ABSENT from the shared
  x86-common fragment (dormant, proven); the canonical shape pins the renamed
  `0001-bore-cachy.patch` and the dormant `bore` entry, 22 names total.

## 2026-11-04 — the first-boot wizard is replaced by bootc-installer install steps

- Owner order L12: the tty1 TUI wizard (`firstboot-user-setup`) no longer
  ships in any image. Every wizard step has an install-side path filled by
  the bootc-installer `system`/`user` steps: user account -> recipe `user`
  (upstream fisherman `CreateUser`, `u.Groups` applied); root password ->
  `rootPassword` -> `SetRootPassword` (chpasswd stdin, pre-hashed crypt
  supported); sudo -> the `sudo` group of the recipe user (installer `sudo`
  switch); ssh policy -> `sshRootLogin` -> `WriteSSHRootPolicy`
  (`sshd_config.d/01-permitrootlogin.conf`); hostname -> recipe `hostname`
  -> upstream `WriteHostname`; hosts bootstrap -> NEW `WriteHostsBootstrap`
  (fisherman overlay): the 127.0.1.1 line of /etc/hosts is rewritten with
  the recipe hostname (`<host>.local <host>`), the same line the wizard
  refreshed; locale / keyboard -> `locale` / `keyboard` -> `WriteLocale`,
  `WriteKeyboard`.
- Deleted: `workflows/bootc-debs-builder/firstbootpostinstall/` (script +
  `getty@tty1.service.d/firstboot.conf`),
  `preinstall/output/firstboot-user-setup/DEBIAN/control`, the `packages.yml`
  deb entry, the `Containerfile` package, the Makefile SHELL_SRCS entry,
  `tests/unit/test_firstboot_helpers.py` and the `firstboot wizard present`
  boot test (replaced by `firstboot wizard removed`).
- Added: `tests/unit/test_install_parity.py` — one assertion per wizard
  step, plus the wizard-remnant-absence checks. Proof: run 41818068561 boot
  test "PASS firstboot wizard removed" on amd64 AND arm64.

# Handoff — Changes

## 2026-11-04 — the hosted NVIDIA image (Containerfile.nvidia) is retired

- Owner order (03/11, lane decision + P-757): the derived-image lane at
  install is the source of truth for the NVIDIA proprietary stack, so the
  hosted `Containerfile.nvidia` image and its build paths are REMOVED.
- Deleted: `Containerfile.nvidia`. The CI image workflow discovers the root
  Containerfiles generically, so no wiring lived in DaemonCores-CI; the
  `CONTAINERFILES` hadolint list (Makefile), the recipe entry of the
  generated `recipe.json` template (the hosted `nvidia_amd64` imgref + its
  `eula` field) and the stale comments (Containerfile, Containerfile.base,
  packages.yml) went with it.
- The lane replaces it: the GPU step records the base payload ref, runs
  `derive gpu-<usage>-nvidia` (gpu-set-stage.py — signed NVIDIA repo + the
  `linux-modules-nvidia` module deb at the release of the user-space, EULA
  label carried by the generated containerfile) and deploys `<base>-nvidia`.
  Kept on purpose: `nvidia-eula-stage`, the `linux-modules-nvidia` debs (base
  of the `gpu-*-nvidia` sets) and the GPU kconfig — all still required by the
  derived lane.
- Tests repointed: `test_nvidia_stack_is_not_a_hosted_image` now asserts the
  absence tripwire (no `Containerfile.nvidia` in the tree) and pins the
  payload of gpu-set-stage.py; the gen-recipe label/arch tests use a neutral
  `Containerfile.vendor` fixture.
- Wiki pages updated: [nvidia-image](nvidia-image) rewritten to the derived
  lane, repo-map, Handoff-File-Map, Handoff-Architecture, coding-rules,
  testing-quality, README/SUPPORT.

## 2026-11-03 — the shared kernel data renamed out of kernel-pve into kernel/

- `7733e6f`: the DATA-only builder dir `kernel-pve/` carried a PVE-lane name
  inside debian-bootc, where no PVE build lives — and the set is a COMMON
  kernel set (two consumers), not a PVE set. Renamed into the existing kernel
  data dir: `workflows/bootc-debs-builder/kernel/patches-shared.yml` (the
  canonical XanMod list) + `kernel/kconfig-shared/` (base, x64vN flavours,
  GPU). Path-only rename, no content change; grep `kernel-pve` over the repo
  = 0 occurrences. Consumers repointed: packages.yml (debian linux-image
  build applies `kernel/patches-shared.yml` and merges
  `kernel/kconfig-shared/`, base + GPU fragments), patch-parity tests
  (`tests/unit/test_kernel_parity.py`), DaemonCores-VE pin `830f1ce`
  (fetch base pinned `7733e6f`, sha pins recomputed — GPU fragment shas
  changed because only their header comments were renamed),
  DaemonCores-CI `1c47cf4` (helper comments + contract tests).
  All five pinned fetches proven by real curl + sha256 re-verification
  after the push.

## 2026-11-03 — kernel-pve build un-duplicated from debian-bootc; patch parity across the two kernels

- Owner order: the kernel-pve BUILD belongs to DaemonCores-VE (the image that
 consumes the kernel); debian-bootc was carrying a duplicate build entry
 (`726c454`).
- The duplicate is GONE: the `kernel-pve` build entry (packages.yml, the
 block + KERNEL_DATA_DIR logic + its native patch list + the staged trixie
 keyring fix) is removed from debian-bootc. debian-bootc keeps the DATA as
 data only: `workflows/bootc-debs-builder/kernel-pve/patches.yml` (the
 canonical XanMod list) and `kernel-pve/kconfig/` (base + GPU + flavour
 fragments).
- PATCH PARITY (owner correction, in force): the debian kernel applys the
 SAME XanMod set — the `linux-image` build calls
 `kernel_apply_patches workflows/.../kernel-pve/patches.yml` on amd64 in
 addition to its own anchor patches (`&kernel-patches`: bore, rocknix), and
 merges the shared kconfig fragments (`kernel-pve/kconfig/x86-common.cfg` +
 `gpu/{amd,intel,nvidia}.cfg`, `KERNEL_GPU` env, `none` disables). The
 x64vN flavour fragments stay the PVE lane's flavour concept. Verify by the
 CI build: the debian kernel deb carries the applied set (the
 `kernel_apply_patches` chain, dry-run all-or-nothing).
- The PVE lane consumes the SAME list by pinned commit + sha256 of
 debian-bootc (the GPU kconfig hash-export pattern, bef03ff extended to the
 patch list and the base kconfig fragment) — one list, two consumers, no
 copy outside debian-bootc. VE applies the owner's trixie keyring fix
 (proxmox-archive-keyring-trixie.gpg pinned sha256 136673be…) which fixes
 the 404 job 125841182524.
- Wiki of that lane: the earlier "kernel-pve lands in debian-bootc, patch
 lists become native" entry is superseded by this one.

## 2026-11-03 — Bootloader of the arm64 images: install-time auto-detection (dual UEFI/U-Boot stack)

- The bootloader is no longer baked per variant: every arm64 image (plain tag
 and `-4k`) now ships BOTH boot stacks — the Fedora-signed GRUB
 (`grub-efi-arm64-signed`, held), `bootupd`, and the U-Boot tooling
 (`u-boot-tools`) — and the one actually installed on the disk is decided at
 installation from the firmware the installer machine booted through:
 UEFI → bootupd installs GRUB exactly like before; U-Boot boards → fisherman
 passes `--bootloader none` so bootc skips the bootloader stage and the
 board's U-Boot firmware serves `/boot` directly.
- Implementation: the fisherman deb overlay gets a `bootloader: "auto"` value
 (rules.go allows it, main.go resolves it — `efiFirmwarePresent()` keys on
 `/sys/firmware/efi`); `gen-recipe.py` and the static `recipe.json` emit
 `"bootloader": "auto"` for every image (amd64 included — UEFI resolves to
 the previous grub2 path, so amd64 behaviour is bit-identical); the
 Containerfile installs bootupd unconditionally and adds
 `grub-efi-arm64-signed` (held) on arm64 whatever the boot profile.
- Scope notes: no kernel variant switch at first boot (the kernel is immutable
 in the OCI; page-size variants are untouched and still the -4k/page-size
 split); packages.yml untouched (G6 frozen); the amd64/UEFI CI boot path is
 unchanged (`install-fs.sh` runs plain bootc install — fisherman is not
 exercised by the boot tests, its change is proven by the overlay guard and
 the Go build in the deb builder).
- Also in the same change: the boot test `arm64 boot stack present (GRUB or
 U-Boot)` became `arm64 carries both boot stacks (GRUB + bootupd + U-Boot
 tooling)` — both stacks must always be present; and the Handoff-Decisions
 citation to the kernel `RUN` was rebased to its new line (Containerfile:243)
 after the edits shifted the file. Known follow-ups, documented here by
 constraint: the real-board U-Boot boot path (extlinux/boot.scr written to
 `/boot`) is not covered by the CI and not proven on hardware yet; the wiki
 rows describing the boot profile split (glossary `Boot profile`, `U-Boot`,
 `BOOT_PKG`, arch) remain to be re-synced.

## 2026-11-03 — MOK enrolment verified end to end in the boot test

- A new boot test, `MOK enrolment carries the image certificates`
 (global test, runs on the signed reference category with Secure Boot
 enforced), closes the enrolment loop inside the guest: every public
 certificate the image ships — `usr/share/debian-bootc/sb_signing.crt`
 plus anything in `usr/share/debian-bootc/mok.d` (`mok-stage`'s
 enrolment set, private-key files never included) — must be found
 byte-for-byte (DER) in the guest's `MokList*` UEFI variables, where the
 boot-test harness enrols the same set in the VM varstore before boot.
 The test needs only python3 (already a suite dependency) and reports
 which variable carries which certificate; its diag dumps the variables
 and the certificate subjects. Signing keys and certificates stay
 generated in CI (`ensure-secrets.sh`), no manual secret. Proven in
 Full Pipeline 41592724246: `PASS MOK enrolment carries the image
 certificates` on both architectures, skipped on the non-SB boot
 categories as designed.

## 2026-11-02 — Debian-capable bootc-image-builder image (Containerfile.bib)

- A `bib_<arch>` image is now built with the other images: `Containerfile.bib`
 rebuilds the `image-builder` binary inside the upstream bootc-image-builder
 runtime from a pinned-by-digest base (sha256:4d8a0d...f05) with the Debian
 ISO path overlay in `workflows/bootc-debs-builder/bootc-image-builder-src`
 (`.patch` and the build-local hash lock, hashed by the content hash). `iso-builder`
 prefers the product `bib_<arch>` image and falls back to the upstream
 builder when the product ships none. `python3-mako` is added to the bib
 runtime for the lorax anaconda-tree stage, and the selinux setfiles
 pre-compiled `.bin` regex conflict is neutralised at build time.

## 2026-11-01 — nvidia-persistenced skipped without NVIDIA hardware; test manifest check

- `nvidia-persistenced.service` exits with an error when no NVIDIA device is present, which made the NVIDIA image test "no failed systemd units" fail in the GPU-less test VM. A unit drop-in (`src/nvidiapreinstall/usr/lib/systemd/system/nvidia-persistenced.service.d/hardware.conf`) adds an `ExecCondition` on the PCI vendor ids in sysfs, so the unit is skipped (not failed) on machines without an NVIDIA GPU. Condition logic checked locally (exit 1 without the vendor id, 0 with it); proven in the pipeline only by the next image test.
- `make test` now runs the shared manifest checker instead of a name/diag line count that also counted the `categories` entries; the SSH host key test diag points to `sshd-keygen`.

## 2026-10-30 — cross-references re-anchored after the docs/ fold

- Audit of every file deleted from the tracked `docs/` tree (commit 2570fdc)
 against this wiki: content fully covered (architecture → Handoff-Architecture,
 justifications/decisions → Handoff-Decisions, all eight inconsistency audits
 and the N/A notices → Handoff-Known-Issues, one-liners included).
- Gaps found were dangling references, not missing content:
 `docs/justifications.md` / `docs/decisions.md` citations in
 [TD-20261018-no-image-signature-policy](tech-debt/TD-20261018-no-image-signature-policy),
 [TD-20261018-reusable-workflow-main-ref](tech-debt/TD-20261018-reusable-workflow-main-ref),
 [TD-20261018-unpinned-base-images](tech-debt/TD-20261018-unpinned-base-images)
 and [Kernel patches](kernel-patches) now point at the matching
 [Handoff-Decisions](Handoff-Decisions) sections.

## 2026-10-29 — docs/ tree folded into this wiki

- The repository `docs/` directory is gone, replaced by a direct
 `docs -> ../debian-bootc.wiki` symlink. Handoff-Architecture now carries
 the former architecture.md + overview (citations re-anchored),
 Handoff-Decisions gained the standing decision record and the long-form
 trade-offs, Handoff-Known-Issues gained the audit and tech-debt record
 (TD index and the code-quality / docker / security audits). The rest of
 the tree (glossary, repo-map, coding-rules, conventions, gotchas,
 operations, reference, minimal, testing-quality, kernel-patches, AGENTS)
 stays as dedicated wiki pages at their former relative paths.
# Handoff — changes

## 2026-10-30 — post-build stages replayed artefact-only (first real boot-test data)

- The Full Pipeline kept failing before the image-test stage could ever run;
 the stages were replayed on the artefacts-only relay (root access per the private access note,
 podman/QEMU/KVM, no install): base + main image built from the published
 APT repo, `install-fs.sh` install, OVMF boot, RAM gate, all 45 manifest
 tests + reboot phase exercised, and the `-gaming` twin built + linted.
- First boot-test findings (all reproducible):
 - stale published `ifupdown2` deb: the shipped `ifupdown2-autoconf` probes
 DHCP with `dhclient -timeout 6`, unsupported by trixie's dhclient
 (4.4.3-P1) → the interface stays `manual`, no IP, the boot test can never
 reach SSH. The repo copy (fe8ad6a) already drops the flag — the fix rides
 in the next debs rebuild (the pipeline picks it up; replay validated the
 current script obtains a lease and the interface gets routable 10.0.2.15).
 - images carry no version stamp: bootc writes
 `/sysroot/.bootc-aleph.json` from the OCI metadata and trixie's bootupctl
 (0.3.2) parses it with a STRICT string schema — null `version`/`timestamp`
 failed `bootloader-update.service` on EVERY boot. Fixed with
 `IMAGE_VERSION`/`IMAGE_CREATED` labels + CI build args (replayed end-to-end:
 the service is active and no failed units remain).
 - three manifest tests never passed on a healthy image: the two-deployment
 count pattern (`*.0` alone could never reach 2), the mask-cycle leaving
 `bootc-fetch-apply-updates.timer` failed for the later "no failed systemd
 units" check, and two rollback checks using guest `jq` the image does not
 ship. All four fixed in `workflows/tests.yml`; full replay now 44/44
 executed tests green (RAM gate disabled on that lane).
 - RAM idle gate: the 10-15 MiB budget is unreachable on the main image
 (~305-320 MiB boot-fresh resident: systemd+journald+udevd+logind+
 netavark+wpa_supplicant). CI now wires the budget per lane (15 for
 minimal, 0 for main until a real budget is decided).
 - live run 40967857374 (the rerun after the wiki-symlink fix): the arm64
 boot-test lanes still fail at the firmware level — AAVMF finds no
 bootable local option and falls back to PXE ("Could not retrieve NBP
 file size"). PENDING: reproduce the arm64 install under TCG/AAVMF with
 the same harness (qemu-system-aarch64 + qemu-efi-aarch64, unavailable on
 the replay host where nothing may be installed).

## 2026-10-30 — kernel-patch unit tests follow the CI standard helper

- `e4ce407` the kernel lane retired `workflows/bootc-debs-builder/lib/`
 `kernel-patches.sh` (DaemonCores-CI `fb5b1a8`): the primitives live in
 `scripts/kernel_helpers.sh` with the new argument order
 (`kernel_apply_patches <manifest> <arch> <version> <tree> [class]`).
 The unit tests source the standard helper now; the stage-order test
 keeps its two patches on independent files because the all-or-nothing
 dry-run runs on the pristine tree (chained patches are the guard's
 refusal). Suite back to 75 green.

## 2026-10-30 — HELPERS_VER bump after deb_helpers re-verifications

- DaemonCores-CI `deb_helpers.sh` gained the lost `deb_overlay_tree`
 re-checks (rewritten `Version:` grep + `EXTRA_EXEC` existence/exec)
 and `--remove-empty-files` for deletion patches
 (proxmox-kernel-helper conversion in DaemonCores-VE) → `HELPERS_VER: 2`
 on the overlay-tree entry here; no build change.

## 2026-10-30 — manifest variants conversion

- `fe8ad6a` ifupdown2 and systemd-timesyncd repackaged as one overlay-tree
 class via manifest variants (house packages.yml format): dirs renamed
 (`ifupdown2postinstall`→`ifupdown2`,
 `timesyncpostinstall`→`systemd-timesyncd`), `+bootc8`/`+bootc1`
 version suffixes, EXTRA_EXEC hooks, Makefile/docs/tests realigned;
 19 expanded entries, pytest 57 OK, doc lints OK.
- `2d3a070` +bootc8 bump with serial-logged DHCP4 probe diagnostics
 (replaces the earlier silent behaviour of `d70173b` +bootc7, which only
 dodged a stale CDN cache).

## 2026-10-21/24 — probe hook and boot contract

- `a58526d` probe hook moved to `/usr/sbin` (dpkg conflict avoided);
 `6318c13` static no-op probe shipped under `/usr/lib/ifupdown2`;
 `68197e6` executable no-op script instead of a `/dev/null` hook.
- `c87f9b8` ssh: ostree-incompatible conditions cleared, `/etc/ssh`
 created at boot; `12e423e` host keys generated after ostree-remount.
- `a46b34c` networking drop-in ordered `After=ostree-remount.service`;
 `06dbe78` + `4a9b36e` shipped the missing `/etc/issue.tpl` with an
 issue template bump (+bootc5).

## 2026-10-20/21 — pipeline and tests

- `0db93ab` kernel version tracked to force a module rebuild on kernel
 bump; `2297f4e` patch lock auto-regenerated on version bump.
- `bfe4f82` boot/reboot SSH timeouts reduced from 900s/300s to 60s each.
- `d7e0e6c` gen-recipe.py moved into `src/buildisopreinstall`;
 `ae3f69d` `basepostinstall` added for scripts shared by both images;
 `eb5c2ee` ostreelayout and signaturepolicy folded into postinstall
 directories; `839d0b4` autoupdate command shipped from there.
- `195c5b7` installer: automatic-updates switch written to the installed
 `/etc` by fisherman (the not-implemented-notion docs line reverted in
 `bf9c2a0`).
- `9aaf0d9` docs(decisions): podman layer cache recorded; the planned
 move to Docker with GitHub Actions noted.

## 2026-10-22 — docs gates

- `153c13b` HEALTHCHECK citations repaired + pre-commit docs gate added;
 `b9379e0` packages.yml line citations refreshed after manifest
 changes (+11 lines).
## 2026-11-03 — kernel-pve lands in debian-bootc, patch lists become native

- DaemonCores-CI `4b428f8`: kernel_prepare consumes the native
 PATCHES_JSON of the entry; patch_guard retains the sha256 build-local
 (`${PATCH_GUARD_LOCK_DIR:-/tmp/patch-guard}`, owner decision: no patch
 lock in git); deb_src_overlay/deb_source_build follow;
 `require-patches: native` resolved by upstream-track.
- debian-bootc `726c454`: the kernel-pve class from DaemonCores-VE
 (PVE packaging + XanMod set, kconfig fragments) lands with the patch
 list as native `patches:` entries; `kernel/patches.yml` and the four
 `-src/patches.lock.json` are deleted from git (`726c454`).
- debian-bootc `7469370`: arm64 image build — u-boot-tools had no
 candidate after apt-list autowipe (run 41609057130); the RUN refreshes
 the lists before the U-Boot install.
- 2026-11-03 : THP arbitration (owner, 12:14 revised) — the embedded lane is `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y` (IA-opti profile primes, critical; madvise pinned off); the arbitration lives in the shared fragment the VE build consumes by pin. Boot-tested: the sysfs THP probe with a diag (`workflows/tests.yml`). Patch-parity unit tests pin the arbitrated set (`tests/unit/test_kernel_parity.py`).
