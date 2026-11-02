---
name: td-20261018-ssh-host-keys-baked-in-image
description: openssh-server is installed at image build time; the host keys are removed from the image layer and regenerated on each deployment by sshd-keygen.service (fixed).
metadata:
  type: tech-debt
  audit_history:
    - date: 2026-10-18
      status: Verified in source
      reviewer: Security audit 0.8.2
      note: first detection
    - date: 2026-10-18
      status: Confirmed by user
      reviewer: Kronn audit validation card
      note: "Confirmed through an audit validation card."
---

# TD-20261018-ssh-host-keys-baked-in-image

- **Area**: Security
- **Category**: security
- **Severity**: High
- **Status**: Fixed
- **Effort**: S
- **Blast radius**: local (1-2 files)

## Problem (fact)
`openssh-server` is installed during the image build [src: file: Containerfile:105]. Debian's package may generate host keys when it is configured, which would put those keys in the published GHCR layer; if they stay there, every machine installed from the same image digest shares one SSH host private key.

## Impact
If the keys are baked in, anyone can pull the private host key from the public image and impersonate any deployed host or run a MITM attack on SSH sessions (including the root-password logins that `firstboot-user-setup` can enable) without triggering a host-key warning.

## Where (pointers)
- `Containerfile:105` — `openssh-server` installed at build time
- `Containerfile:175` — `rm -f /etc/ssh/ssh_host_*` at the end of the layout `RUN`
- `src/basepostinstall/etc/systemd/system/sshd-keygen.service.d/ostree.conf` — drop-in on `sshd-keygen.service` (shipped by `openssh-server`)
- `workflows/tests.yml:430-435` — runtime test `SSH host keys regenerated at first boot`

## Resolution
Fixed. The state in the repo today:
- `rm -f /etc/ssh/ssh_host_*` runs in the `RUN` that follows `COPY ./src/basepostinstall /`, so no key from the image layer survives [src: file: Containerfile:173-175].
- Keys are generated on the deployed machine by the distribution's own `sshd-keygen.service`, adapted to ostree by a drop-in: `After=ostree-remount.service`, `ConditionFirstBoot=` and `ConditionPathIsReadWrite=` cleared, and `ExecStartPre=mkdir -p /etc/ssh` [src: file: src/basepostinstall/etc/systemd/system/sshd-keygen.service.d/ostree.conf:1-26]. `ssh-keygen -A` never overwrites existing keys, so later boots do not rotate them.
- The dedicated `ssh-host-keygen.service` that commit 1ca6240 introduced no longer exists: commit 12e423e removed it, together with its `systemctl enable` calls, because it duplicated `sshd-keygen.service`. `src/debianpostinstall/etc/systemd/system/` now only holds the `systemd-logind.service.d/headless.conf` drop-in.
- Runtime test `SSH host keys regenerated at first boot` (`test -f /etc/ssh/ssh_host_ed25519_key`) runs on the booted image [src: file: workflows/tests.yml:430-431]. It proves the keys exist after boot; it does not compare them with the image layer, which the `rm -f` above guarantees by construction.
