# debian-bootc

`debian-bootc` builds Debian 13 as a bootc/OSTree operating-system image: it packages the bootc stack Debian does not provide, assembles OCI images, boots them under QEMU for runtime validation, and generates installer artifacts. It is the base image of the DaemonCores stack (DaemonCores-VE builds on it).

Notable: images carry a cosign signature policy — hosts require this repository's signature for `ghcr.io/daemoncores/debian-bootc` (hosts installed before the policy pick it up on their first update to a signed image, which is the last update they accept without verification).

## Positioning and status

`debian-bootc` is a **Developer Alpha** foundation for building immutable, Debian-based distributions, not a desktop distribution: derived images choose their own packages, services and interface. The OCI base image is a blank Debian template with no graphical interface. The CI/CD is being debugged, a git-flow separation of release channels is a requirement of that rework, and the installer ISOs currently on the Releases are known to be broken. See the repository README for the full status table.

## Handoff
* [Handoff-Current-State](Handoff-Current-State)
* [Handoff-Changes](Handoff-Changes)
* [Handoff-Dev-Flow](Handoff-Dev-Flow)
* [Handoff-Features](Handoff-Features)
* [Handoff-File-Map](Handoff-File-Map)
* [Handoff-Known-Issues](Handoff-Known-Issues)
* [Handoff-Configuration](Handoff-Configuration)
* [Handoff-Decisions](Handoff-Decisions)
* [Handoff-Architecture](Handoff-Architecture)

## Reference set
* [Architecture (current)](Architecture)
* [AGENTS (tiered context)](AGENTS)
* [Glossary](glossary)
* [Repo map](repo-map)
* [Coding rules](coding-rules)
* [Debug & operations](operations/debug-operations)
* [Reference: Python](reference/Reference-Python)
* [Reference: Shell](reference/Reference-Shell)
* [Kernel patches](kernel-patches)
* [Testing & quality](testing-quality)
* [Building images and the kernel](building)
* [ISO installer build model](iso-installer-design)
* [NVIDIA image](nvidia-image)
* [Tech-debt and audit record](Handoff-Known-Issues)

## Design
* [Design](Design)

The repository exposes it as a direct `docs -> ../debian-bootc.wiki` symlink: the former tracked `docs/` tree (reference set, audits, tech-debt) was folded into this wiki in the same commit that removed the directory. If the GitHub wiki is enabled later, point `../debian-bootc.wiki` at `git@github.com:DaemonCores/debian-bootc.wiki.git` and push.