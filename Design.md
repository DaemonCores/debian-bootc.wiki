# Design — debian-bootc

## Layers

```
Debian 13 base
 ├─ bootc stack packaged here (bootc, ostree, composefs, bootupd)
 │ — what Debian does not ship, this repository repacks
 ├─ postinstall payload (src/basepostinstall + buildisopreinstall)
 │ — first-boot setup, ostree layout, signature policy, autoupdate
 ├─ repacked host packages (packages.yml variants)
 │ — ifupdown2 bootc-aware configuration, systemd-timesyncd
 ▼
 OCI image (amd64 released, arm64 in the matrix) → signed (cosign)
 → boot-tested under QEMU (boot, reboot, SSH)
 → installer artifacts (ISO online/offline)
```

## Consumers

- `DaemonCores-VE` builds its PVE image FROM this base
 (`Containerfile.base` → `FROM debian-bootc:latest`), replacing the
 in-place host build with versioned, rollbackable images.
- Installed hosts upgrade through bootc against the signed GHCR
 images; the signature policy makes unsigned substitutions fail.

## Docs model

- One tier: the wiki IS the documentation — the repository exposes it
 through a direct `docs -> ../debian-bootc.wiki` symlink (the former
 tracked `docs/` tree was folded into this wiki). English with British
 spelling. The wiki updates in the same commit as the change it describes.