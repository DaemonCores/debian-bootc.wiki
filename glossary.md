# Glossary

Terms used across `debian-bootc` code, CI and docs. One line per term; follow the link for detail.

## Architecture

| Term | Definition |
|------|------------|
| bootc | Bootable OCI container tooling: the OS is shipped as a container image and deployed/updated by `bootc`; built from source here as a `.deb` [src: file: workflows/bootc-debs-builder/packages.yml:2296]. See [architecture](Handoff-Architecture). |
| OSTree | Content-addressed object store for bootable OS trees; provides the atomic `/usr` deployment [src: file: workflows/bootc-debs-builder/preinstall/output/ostree/DEBIAN/control:13]. |
| composefs / libcomposefs | Integrity-protected filesystem image library used by OSTree; enabled for the root via `[composefs] enabled=yes` [src: file: workflows/bootc-debs-builder/ostreepostinstall/usr/lib/ostree/prepare-root.conf:5]. |
| `prepare-root.conf` | OSTree config shipped in the `ostree` deb: read-only sysroot plus composefs root [src: file: workflows/bootc-debs-builder/ostreepostinstall/usr/lib/ostree/prepare-root.conf:1]. |
| OSTree filesystem layout | `/home`, `/root`, `/mnt`, `/srv`, `/opt` are symlinks into `/var` so the read-only `/usr` can be swapped atomically [src: file: Containerfile:103]. See [justifications § OSTree filesystem layout](Handoff-Decisions#ostree-filesystem-layout). |
| bootupd | Cross-distribution EFI bootloader update manager [src: file: workflows/bootc-debs-builder/preinstall/output/bootupd/DEBIAN/control:13]. |
| BLS | Boot Loader Specification entries; the custom GRUB is built with BLS support for the deployment model [src: file: workflows/bootc-debs-builder/preinstall/output/grub-efi-amd64-signed/DEBIAN/control:12]. |
| dracut | Initramfs generator used for the bootc/OSTree boot path [src: file: workflows/bootc-debs-builder/bootcpostinstall/usr/local/bin/bootc-finalize:5]. |
| `bootc-finalize` | Build-time script: moves the newest kernel into `/usr/lib/modules/<kver>`, regenerates the initramfs and stages signed shim/GRUB EFI binaries for bootupd [src: file: workflows/bootc-debs-builder/bootcpostinstall/usr/local/bin/bootc-finalize:3]. |
| `zz-bootc-finalize` | Kernel `postinst.d` hook shipped in the `bootc` deb so downstream images that install/update a kernel get it finalized [src: file: workflows/bootc-debs-builder/bootcpostinstall/etc/kernel/postinst.d/zz-bootc-finalize:3]. |
| bootc lint | bootc's image validation; fails if a second `/usr/lib/modules/<kver>/` exists (hence no stock Debian kernel) [src: file: Containerfile:48]. |
| `policy-rc.d` | Build-time hook returning `101` so no daemon starts inside the build container; removed at the end of the build [src: file: src/debianpreinstall/usr/sbin/policy-rc.d:3] [src: file: src/basepostinstall/usr/libexec/debian-bootc/ostree-layout:31]. |
| Preinstall / postinstall overlay | `src/*preinstall/` and `src/*postinstall/` trees copied into the image before/after package installation; `workflows/bootc-debs-builder/*postinstall/` are the equivalent per-package overlays [src: file: Containerfile:153] [src: file: docs/Handoff-Architecture.md:27]. See [architecture § Repository layout](Handoff-Architecture#repository-layout). |
| Image | The general-purpose image defined by `Containerfile` on top of `Containerfile.base` [src: file: Containerfile.base:10]. |
| Automatic updates | Always on: the bootc package enables `bootc-fetch-apply-updates.timer`. A symlink `/etc/systemd/system/bootc-fetch-apply-updates.timer -> /dev/null` switches them off; there is no separate lock image. |
| `org.daemoncores.unsigned-kernel-image` | Image label asking the CI for a `<tag>-nosign` twin that installs the unsigned kernel (`both` signing mode) [src: file: Containerfile:20]. |
| Image tag | `<tag>_<arch>` per architecture, plus the manifest-list tags such as `latest` [src: file: docs/Handoff-Architecture.md:80]. `Containerfile.iso` uses the same form [src: file: Containerfile.iso:28]. |
| Kernel variant (`KERNEL_VARIANT`) | Build arg selecting the kernel package `linux-image-${KERNEL_VARIANT}-${ARCH}`; default `minimal` (the kernel flavour name, not an image) [src: file: Containerfile:234]. |
| `linux-image-minimal-<arch>` | Virtual package name provided by the project's custom kernel deb `daemoncores-kernel-<kver>` [src: file: workflows/bootc-debs-builder/packages.yml:457]. |
| Kernel module packages | `linux-modules-arm-device` (one package per device: `linux-modules-rpi3`, `-rpi4`, `-rpi5`, `-rk3588`), built from the `kernel/modules/<device>` overlays on top of the kernel's own `.config`; the arch overlay content is FOLDED into `kernel/config` (the '# arm64 built-in' / '# amd64 built-in' sections, former =m options promoted =y) and the `kernel/modules/arm`/`x86_64` files are gone [src: file: workflows/bootc-debs-builder/packages.yml:525] [src: file: .ci/scripts/image-ci/build-arch.sh:378]. |
| `BOOT_PKG` | Build arg for the boot package: `grub-efi-amd64-signed` on amd64, `grub-efi-arm64-signed` on arm64 generic, `u-boot-tools` on arm64 embedded [src: file: Containerfile:58]. |
| `PRODUCT_NAME` | Build arg of the product layer, written to `/usr/lib/bootc/product-name`, consumed by boot finalization tooling; the base is neutral and falls back to the os-release name [src: file: Containerfile:8]. |
| `BOOTC_GPG_SHA256` | SHA-256 of the APT signing key, derived by the CI from `APT_GPG_KEY` and checked during the build [src: file: Containerfile:54] [src: file: Containerfile.base:33]. |
| Package manifest | `workflows/bootc-debs-builder/packages.yml`: one entry per `.deb` with `name`, `upstream`, `deps`, `sources`, `deb-glob`, `env`, `secret-env`, `build` [src: file: workflows/bootc-debs-builder/packages.yml:2]. |
| Repack | Package built from an existing Debian package (`upstream` field) plus a bootc overlay, e.g. ifupdown2, systemd-timesyncd [src: file: workflows/bootc-debs-builder/packages.yml:5] [src: file: workflows/bootc-debs-builder/packages.yml:1096]. |
| Wave | Group of packages with no pending `deps`, built in parallel; `deps` create later waves [src: file: workflows/bootc-debs-builder/packages.yml:3] [src: file: workflows/bootc-debs-builder/packages.yml:6]. |
| Content cache | Per-deb reuse: declared `sources` and `env` are hashed; unchanged packages are restored instead of rebuilt [src: file: workflows/bootc-debs-builder/packages.yml:7] [src: file: workflows/bootc-debs-builder/packages.yml:10]. See [justifications § Content-addressed package reuse](Handoff-Decisions#content-addressed-package-reuse). |
| Buildenv | Toolchain image `ghcr.io/<owner>/<repo>-buildenv` assembled with buildah from `workflows/env.yml`; package builds run inside it [src: file: workflows/env.yml:5]. |
| Test manifest | `workflows/tests.yml`: tests run over SSH on a QEMU/KVM boot of the installed image; failure blocks the push [src: file: workflows/tests.yml:1]. |
| `diag` | Required per-test command run over SSH on failure to capture state; missing `diag` fails the build [src: file: workflows/tests.yml:9]. |
| `arch` gate | Optional test field restricting a test to `amd64`/`arm64`; mismatches report SKIP [src: file: workflows/tests.yml:13]. |
| Thin caller | `.github/workflows/pipeline.yml` only declares triggers/concurrency and calls the shared `full-pipeline.yml` [src: file: .github/workflows/pipeline.yml:3]. |
| Stage / auto-skip | Pipeline stages (env, debs, image, iso, img) skipped on push when untouched; manual runs select stages via `run_*` inputs [src: file: .github/workflows/pipeline.yml:8] [src: file: .github/workflows/pipeline.yml:27]. |
| Module signing mode | `nosign` / `sign` / `both`, default from `config.yml`, overridable via the `sign_modules` dispatch input [src: file: config.yml:4] [src: file: config.yml:11]. |

## Domain

| Term | Definition |
|------|------------|
| bootc-installer system step | Install-time screen of the GTK installer filling root password, sudo, ssh policy, hostname, locale and keyboard into the recipe [src: file: workflows/bootc-debs-builder/bootc_installer/defaults/system.py:1]. |
| `ifupdown2-autoconf` | Boot-time generator for `/etc/network/interfaces` (DHCP on first ethernet NIC, DHCPv6 probe); runs only while its marker line is present [src: file: workflows/bootc-debs-builder/ifupdown2/usr/sbin/ifupdown2-autoconf:3]. |
| `domain-set` | Renders `/etc/hosts` and `/etc/issue` from templates using the global IPv4, short hostname and DHCP domain [src: file: workflows/bootc-debs-builder/ifupdown2/usr/sbin/domain-set:3]. |
| Networking profiles | The image uses ifupdown2 [src: file: docs/Handoff-Decisions.md:101]. |
| Networking profiles | The image uses ifupdown2 [src: file: docs/Handoff-Decisions.md:110]. |
| Installer ISO | Live image from `Containerfile.iso` (cage + bootc-installer + fisherman) converted to ISO by bootc-image-builder [src: file: Containerfile.iso:5]. See [architecture § Installation media](Handoff-Architecture#installation-media). |
| Online / offline ISO | Online ISO pulls the registry image during install; offline ISO embeds an OCI archive [src: file: docs/Handoff-Architecture.md:104]. |
| bootc-installer | Graphical GTK4 frontend for bootc OS installation [src: file: workflows/bootc-debs-builder/preinstall/output/bootc-installer/DEBIAN/control:20]. |
| fisherman | bootc disk installer backend (Go), run by the live user via `pkexec` [src: file: workflows/bootc-debs-builder/preinstall/output/fisherman/DEBIAN/control:10] [src: file: Containerfile.iso:13]. |
| Recipe | `recipe.json` listing installable images for the installer, regenerated by `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py:2]. |
| Live user | ISO user autologged on tty1 that launches cage → bootc-installer [src: file: Containerfile.iso:12]. |
| Gallium | Optional arm64 "Linux Gallium .img" stage of the shared pipeline, disabled in this repo (no Gallium phone target) [src: file: .github/workflows/pipeline.yml:49] [src: file: .github/workflows/pipeline.yml:79]. <!-- TODO: ask user --> |

## Environments

| Term | Definition |
|------|------------|
| amd64 | Current installation target; ISO is amd64-only [src: file: README.md:74] [src: file: docs/Handoff-Architecture.md:116]. |
| arm64 | Supported in CI/manifests but still being validated; uses signed GRUB on the generic boot profile and U-Boot on the embedded one [src: file: README.md:74] [src: file: Containerfile:58]. |
| SBC targets | Kernel module packages for Raspberry Pi 3/4/5 and Rockchip RK3588 boards [src: file: .ci/scripts/image-ci/build-arch.sh:378]. See [building § Architecture boundary](building#architecture-boundary). |
| Raspberry Pi `.img` | Optional arm64 disk-image stage (`run_img_rpi`, default off) [src: file: .github/workflows/pipeline.yml:44]. |
| QEMU/KVM test VM | Virtual disk the image is installed to and booted (UEFI) for runtime tests [src: file: workflows/tests.yml:2]. |
| Build container | Podman build with `--format docker`; no init, so services are blocked by `policy-rc.d` [src: file: README.md:118] [src: file: src/debianpreinstall/usr/sbin/policy-rc.d:3]. |

## External

| Term | Definition |
|------|------------|
| DaemonCores-CI | Shared repo holding the reusable `full-pipeline.yml@main` job graph [src: file: .github/workflows/pipeline.yml:71]. |
| DaemonCores-VE | Downstream project consuming the published `latest` image as its base [src: file: docs/Handoff-Architecture.md:19]; the reason the full image uses ifupdown2 [src: file: docs/Handoff-Decisions.md:101]. It is the maintainer's renamed fork of Proxmox VE: "Proxmox VE", "Proxmox bootc", "Proxmox-Atomic" and "DaemonCores VE" in code, comments or docs all mean this one project [src: user:maintainer:2026-10-18: disc-dc54c008] [src: file: workflows/bootc-debs-builder/bootcpostinstall/etc/kernel/postinst.d/zz-bootc-finalize:6]. |
| GHCR | GitHub Container Registry; publishes images and the buildenv [src: file: README.md:143] [src: file: workflows/env.yml:5]. |
| GitHub Pages APT repo | One signed APT repository per release channel on one site: `https://daemoncores.github.io/debian-bootc/edge` (develop), `/stable` (main), `/security` (rebuilt from stable); the old root URL is no longer served [src: file: Containerfile.base:70]. |
| GitHub wiki | IS the documentation: `docs/` is a direct symlink to this wiki; pages update in the same commit as the change. |
| cosign / Sigstore | Image signing with a per-repository key kept in repository secrets, keyless OIDC only as a fallback [src: file: docs/Handoff-Decisions.md:127]. |
| DaemonCores-VE | Downstream project consuming the published `latest` image as its base [src: file: docs/Handoff-Architecture.md:19]; the reason the full image uses ifupdown2 [src: file: docs/Handoff-Decisions.md:110]. It is the maintainer's renamed fork of Proxmox VE: "Proxmox VE", "Proxmox bootc", "Proxmox-Atomic" and "DaemonCores VE" in code, comments or docs all mean this one project [src: user:maintainer:2026-10-18: disc-dc54c008] [src: file: workflows/bootc-debs-builder/bootcpostinstall/etc/kernel/postinst.d/zz-bootc-finalize:6]. |
| GHCR | GitHub Container Registry; publishes images and the buildenv [src: file: README.md:87] [src: file: workflows/env.yml:5]. |
| GitHub Pages APT repo | Signed APT repository served from `https://daemoncores.github.io/debian-bootc` [src: file: Containerfile.base:32] [src: file: README.md:89]. |
| GitHub wiki | IS the documentation: `docs/` is a direct symlink to this wiki; pages update in the same commit as the change. |
| cosign / Sigstore | Image signing with a per-repository key kept in repository secrets, keyless OIDC only as a fallback [src: file: docs/Handoff-Decisions.md:134]. |
| bootc-image-builder | Tool converting the installer image to an ISO via dracut live squashfs [src: file: Containerfile.iso:5]. |
| cage | Single-app Wayland compositor hosting the installer [src: file: Containerfile.iso:8]. |
| shim / Secure Boot | Signed EFI chain staged by `bootc-finalize`; GRUB EFI package signed with `SB_SIGNING_KEY`/`SB_SIGNING_CERT` [src: file: workflows/bootc-debs-builder/bootcpostinstall/usr/local/bin/bootc-finalize:5] [src: file: README.md:146]. |
| U-Boot | arm64 bootloader tooling (`u-boot-tools`) used instead of GRUB by the `embedded` boot profile [src: file: Containerfile:56]. |
| Boot profile | `generic` (UEFI, Fedora GRUB: amd64, arm64 PCs, servers, VMs) or `embedded` (arm64 boards loading U-Boot); declared by `LABEL org.daemoncores.boot-profile`, generic when absent [src: file: Containerfile:53]. |
| Dependabot | Automated update PRs for actions [src: file: .github/dependabot.yml:1]. |

## Abbreviations

| Abbrev | Expansion |
|--------|-----------|
| BLS | Boot Loader Specification [src: file: workflows/bootc-debs-builder/preinstall/output/grub-efi-amd64-signed/DEBIAN/control:12] |
| OCI | Open Container Initiative (image format) [src: file: workflows/bootc-debs-builder/preinstall/output/bootc/DEBIAN/control:12] |
| SB | Secure Boot (`SB_SIGNING_KEY`, `SB_SIGNING_CERT`) [src: file: README.md:146] |
| PAT | Personal Access Token (`PAT_PKG`, GHCR pull/publish) [src: file: README.md:143] |
| OIDC | OpenID Connect — GitHub Actions identity, used by cosign only for the keyless fallback [src: file: docs/Handoff-Decisions.md:127] |
| SB | Secure Boot (`SB_SIGNING_KEY`, `SB_SIGNING_CERT`) [src: file: README.md:90] |
| PAT | Personal Access Token (`PAT_PKG`, GHCR pull/publish) [src: file: README.md:87] |
| OIDC | OpenID Connect — GitHub Actions identity, used by cosign only for the keyless fallback [src: file: docs/Handoff-Decisions.md:134] |
| SBC | Single-board computer (arm64 targets) [src: file: Containerfile:242] |
| DTB | Device Tree Blob, board-specific on arm64 [src: file: docs/building.md:65] |
| GHCR | GitHub Container Registry [src: file: README.md:143] |
| ISO | Installer image file produced by `Containerfile.iso` [src: file: Containerfile.iso:5] |
| TUI | Text user interface; the tty1 wizard is REPLACED by the GTK bootc-installer [src: file: workflows/bootc-debs-builder/bootc_installer/defaults/system.py:1] |
