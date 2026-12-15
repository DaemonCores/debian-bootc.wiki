# Building images and the kernel

`Containerfile` defines the Debian 13 bootc image; `Containerfile.base` holds the layers it shares with the other images. This page covers the build arguments, local builds, the kernel and the architecture boundary.

## Build arguments

| Argument | Default | Meaning |
| --- | --- | --- |
| `ARCH` | `amd64` | Debian architecture used in kernel and module package names. |
| `BOOT_PKG` | `grub-efi-amd64-signed` | Architecture-specific boot package. |
| `FIRMWARE_PKGS` | empty | Additional firmware packages. |
| `KERNEL_CMDLINE_SERIAL` | empty | Extra serial-console kernel arguments. |
| `KERNEL_VARIANT` | `minimal` | Kernel flavour name: selects `linux-image-<variant>-<arch>`. |
| `PRODUCT_NAME` | empty | `Containerfile` only: display name written to `/usr/lib/bootc/product-name` and consumed by the boot finalization tooling; the base stays neutral and falls back to the os-release name when empty. |

The expected kernel and module packages must already exist in the project's APT repository.

## Local builds

The image is built on `Containerfile.base` (SSL prerequisites, the trusted bootc APT repository carrying `BOOTC_APT_URL`/`BOOTC_GPG_SHA256`, and the shared bootc socle: bootc, ostree, composefs, skopeo, podman and its rootless stack, the bootc install tools, the dracut stack and the login/console/systemd PAM stack — no kernel, no firmware, no GRUB, no product name). Build it first with the same `ARCH`, tagged `localhost/debian-bootc-base:latest`, the default of the `BASE_IMAGE` build argument (`make build-base` does it). The CI builds it once per job and never pushes it.

```bash
podman build --format docker \
 --build-arg ARCH=amd64 \
 -f Containerfile.base \
 -t localhost/debian-bootc-base:latest .
```

amd64 example:

```bash
podman build --format docker \
 --build-arg ARCH=amd64 \
 --build-arg BOOT_PKG=grub-efi-amd64-signed \
 --build-arg KERNEL_VARIANT=minimal \
 -f Containerfile \
 -t debian-bootc:local .
```

arm64 example on a native arm64 host (build the base with `--build-arg ARCH=arm64` first):

```bash
podman build --format docker \
 --build-arg ARCH=arm64 \
 --build-arg "BOOT_PKG=grub-efi-arm64-signed" \
 --build-arg BOOT_PROFILE=generic \
 --build-arg FIRMWARE_PKGS="firmware-linux-free firmware-misc-nonfree" \
 --build-arg KERNEL_CMDLINE_SERIAL="console=ttyAMA0,115200 console=ttyS0,115200 console=ttyAML0,115200" \
 --build-arg KERNEL_VARIANT=minimal \
 -f Containerfile \
 -t debian-bootc:local .
```


## Container guest image (LXC)

`Containerfile.lxc` builds the same Debian trixie userspace for a container
guest (a Proxmox LXC container, a pvect-ostree stack) instead of a machine.
The shared base carries the bootc install socle - bootc alone is ~450 MB of
its ~990 MB - so the image purges `bootc`, the boot/install tools (parted,
fdisk, dosfstools, cryptsetup, kpartx, mdadm) and the dracut stack, and
installs only what a guest needs (see the file). It has no kernel, no
firmware, no bootloader and no GPU user-space: the host owns all of them, so
the CI builds it like any other image but never boot-tests it (the tag
`lxc` is in the boot-test skip list of the shared workflow).

    podman build --format docker -f Containerfile.base -t localhost/debian-bootc-base:latest .
    podman build --format docker -f Containerfile.lxc -t localhost/debian-bootc-lxc:local .

Measured on the local base built from the same sources: ~410 MB after the
purge, against ~3.4 GB for the machine image.

Correction (verified 2026-12-15): the boot-test skip of the `lxc` tag is not
on CI main yet (DaemonCores-CI branch `fix/tk-be0319-boot-test-skip-lxc`,
`e210436`; CI main defaults to `iso bib`), and the machine image measures
3824 MB locally (`localhost/debian-bootc-fix:amd64`, `du -smx /`), the
published `:latest` 3.72 GB; the ~3.4 GB figure was not reproduced.

## Kernel and auto-update

- The kernel is not built by the Containerfile: `linux-image-${KERNEL_VARIANT}-${KERNEL_PROFILE}-${_flavour}` is installed (in a `RUN` of its own, after every other package, so the `-nosign` twin shares all the layers before it) from the project APT repository and resolves to the custom `daemoncores-kernel-<kver>` package (published as `linux-image-common_*.deb`) through its `Provides: linux-image-minimal-<arch>`. On arm64 a second kernel with 16 KB pages is published as `linux-image-common-16k_*.deb` and provides `linux-image-minimal-16k-arm64`; the opt-in `<tag>-16k` image installs it through `KERNEL_SUFFIX=-16k`, and the plain arm64 image installs the 4 KB kernel (see [kernel-patches.md](kernel-patches)). The package Conflicts with and Replaces the Debian `linux-image-<kver>` it overlaps, following the ostree package model. Until the kernel build has published its first `.deb`, the install fails because the package exists in no repository (expected).
- The kernel config fragments and per-device module lists live in THIS repository — `workflows/bootc-debs-builder/kernel-src/` (owner 11/11 R-870b/R-871b: the engine keeps NO kernel data; the 11-03 engine-store arbitration is superseded); `KERNEL_VARIANT=minimal` is the default flavour name and installs the kernel built from them.
- Memory: the kernel keeps every driver (as modules, loaded by udev only when the device exists) and drops kernel machinery instead: BTF, the function tracer, profiling hooks, scheduler statistics, kexec and crash dump, the embedded config, and on x86_64 `NR_CPUS` 8192 → 512 [src: file: workflows/bootc-debs-builder/kernel-src/config.cfg:1038] [src: file: workflows/bootc-debs-builder/kernel-src/config.cfg:4269]. The 10-15 MB idle target is a direction, not a measured result: the options are applied but no boot has been measured, and the distribution userspace (systemd, dbus, sshd) already uses more than that on its own.
- Auto-update: The bootc package enables `bootc-fetch-apply-updates.timer`, so updates are on by default. To opt out, create a symlink in `/etc`: `ln -s /dev/null /etc/systemd/system/bootc-fetch-apply-updates.timer` (the unit is then masked). bootc-installer exposes this as a switch on the "Automatic Updates" step (on by default); the installer hands the choice to fisherman, which writes the link into the installed `/etc`. On a device installed without bootc-installer (an embedded board flashed from a disk image), the `autoupdate` command does the same: `autoupdate disable` creates the link and reloads systemd, `autoupdate enable` removes it (and refuses to delete a real unit file at that path), `autoupdate status` reports the current state [src: file: src/basepostinstall/usr/bin/autoupdate:35-61]. The VM tests cover both states and the command. Nothing in this repository reads `/usr/lib/bootc/autoupdate` any more.

## Architecture boundary

On amd64 the boot package is the project's signed GRUB package. On arm64 the `embedded` boot profile expects U-Boot tooling and installs the generic ARM module set plus Raspberry Pi 3/4/5 and RK3588 module overlays.

A generic arm64 image does not make every board directly bootable. Board firmware, U-Boot configuration, DTB selection, storage layout, and console configuration remain platform responsibilities.

## Embedded profile and adding a board or chip

The `embedded` boot profile (`LABEL org.daemoncores.boot-profile`) is for arm64
boards whose firmware loads U-Boot; Android phones are out of scope (separate
repository). It changes only the boot stack: the kernel is the same single
kernel and the per-board hardware support is a module package.

To add a board or chip:

1. Create `workflows/bootc-debs-builder/kernel-src/modules/embeded/<chip>.cfg` with only the
 options specific to that chip (SoC platform, controllers, drivers). Options
 shared by all ARM devices belong in the `# arm64 built-in` section of
 `kernel/config` (folded there from the deleted `kernel/modules/arm` overlay,
 =m options promoted =y), and options shared by every device in `kernel/config`.
2. Add `<chip>` to the `variants` of `linux-modules-arm-device` in
 `workflows/bootc-debs-builder/packages.yml`, with a `deps` on
 `linux-image` (4 KB kernel) or, plus `env: {KERNEL_SUFFIX: "-16k"}`,
 on `linux-image-16k` (16 KB kernel), as the existing chips do. The CI expands one build job per
 variant and passes the name as `DEVICE`; the build script is shared.
3. Add the chip to the `ARM_DEVICES` default of `Containerfile` (4 KB kernel)
 or to the 16 KB list in
 `DaemonCores-CI/.github/workflows/bootc-build.yml` (`arm_devices`).
4. Check the symbols against the current kernel with
 `check_kconfig.py --tree <kernel source> kernel/config kernel/modules/<chip>`.
5. A device patch is only added if mainline lacks the driver; it follows the
 module-or-kernel rule in [kernel-patches.md](kernel-patches).

Firmware, U-Boot configuration, DTB selection and storage layout stay the
responsibility of the platform, as stated above.

## Validation checklist

Before publishing an image, verify at least:

- the correct architecture-specific kernel and modules are installed;
- the initramfs contains the bootc and OSTree integration;
- the target firmware can load the selected kernel and DTB;
- the bootc update timer is enabled (updates on by default).
