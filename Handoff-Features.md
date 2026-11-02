# Handoff — features

- **Debian 13 bootc base image**: bootc stack packaging (bootc, ostree,
 composefs, bootupd), bootloader path, first-boot setup, installer
 infrastructure; amd64 release target, arm64 in the pipeline.
- **Cosign signature policy** shipped in the image: hosts require this
 repository's signature for `ghcr.io/daemoncores/debian-bootc`
 (`/etc/containers/policy.json`); signing pin lives in
 `/etc/pki/containers/image-signing.pub`.
- **Repacked host packages** (`packages.yml`): ifupdown2 (bootc-aware
 configuration + first-boot bridge generation) and systemd-timesyncd
 as one overlay-tree class expanded through manifest variants; the
 version suffix follows `+bootcN` bumps.
- **Network boot contract**: DHCP probe hook (no-op, executable, in
 `/usr/sbin`), `After=ostree-remount.service` drop-in, serial log of
 the DHCP4 probe; SSH host keys generated after ostree-remount with
 `/etc/ssh` created at boot.
- **Kernel and modules**: kernel version tracked to force a module
 rebuild on kernel bump, patch lock auto-regenerated on version bump;
 own kernel pipeline (kernel.org + BORE, patch_guard, XanMod
 rejected — collision), independent of the DaemonCores PVE kernel lane.
- **Installer and ISOs**: `Containerfile.iso`, `Containerfile.minimal`,
 kickstart assets, automatic-updates switch written by fisherman,
 gen-recipe under `src/buildisopreinstall`, shared scripts in
 `src/basepostinstall`.
- **Tests**: QEMU boot + reboot validation with 60s SSH timeouts,
 unsigned-kernel twin-suffix matrix checks; pytest suite green.