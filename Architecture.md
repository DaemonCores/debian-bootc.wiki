# Architecture — debian-bootc

Current, verified entry point into the repository. It is deliberately short:
the detailed file-by-file map is [repo-map](repo-map), the narrative reference is
[Handoff-Architecture](Handoff-Architecture), and the step-by-step flows are
under `architecture/sequences/`.

## What the repository is

`debian-bootc` produces Debian 13 (Trixie) as a bootc/OSTree operating-system
image. It packages the bootc stack Debian does not ship, assembles OCI images
with Podman, installs and boots them under QEMU for runtime validation, and
publishes installer artifacts. It is the base of the DaemonCores stack
(`proxmox-ve-bootc` builds on the published image, `DaemonCores-VE` on that).

There is no application code: Containerfiles, YAML manifests, filesystem
overlays, kernel config fragments and one Python helper
(`src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py`).

## Layers

```
Containerfile.base   shared base: debian:trixie + keyring + the signed APT repo
      |
      +-- Containerfile        the image (`latest` family) — bootc stack, kernel,
      |                        SSH, Podman, ifupdown2, first-boot setup
      +-- Containerfile.iso    live installer (cage + fisherman + bootc-installer)
      +-- Containerfile.bib    bootc-image-builder with the Debian-capable ISO
                               selection (osbuild runtime, only the builder
                               binary is rebuilt from source)
```

`Containerfile.base` is not an image variant: every job builds it once, then the
variant on the same layers, and never pushes the base. Each other root-level
`Containerfile*` becomes a tag family; per-architecture tags `<tag>_<arch>` and a
multi-arch manifest `<tag>` are published to
`ghcr.io/daemoncores/debian-bootc`.

## Package layer (`workflows/bootc-debs-builder/`)

`packages.yml` declares 15 entries, read by the shared `bootc-debs-builder.yml`
workflow: 4 kernel/GPU package entries (`linux-image-profile`,
`linux-modules-arm-device`, `linux-modules-gpu`, `gpu-userspace`), the signed GRUB
builds for both architectures, `bootupd`, `libcomposefs`, `ostree`, `bootc`,
`fisherman` (Go install backend), `bootc-installer` (GTK4 wizard), `podman`,
`netavark`, plus `overlay-tree`.

Each entry declares `sources` (hashed), `env`, a `build` script and optional
`track:` (upstream GitHub release resolution) and `deps`. Declared dependencies
become build waves: independent packages build in parallel, a package is
scheduled after everything it declares. When neither sources, upstream version,
env nor build script changed, the published deb is reused instead of rebuilt.

Kernel inputs live in `workflows/bootc-debs-builder/kernel-src/` (config
fragments, pages, patches) and are built against the shared kernel data exported
by the engine as `CI_KERNEL_SHARED` (`DaemonCores-CI/build-deb/kernel-shared/`) —
this repository carries no copy of the shared patch set.

The build environment is `workflows/env.yml`, assembled by the shared
`build-env.yml` workflow with buildah (no Containerfile) into
`ghcr.io/daemoncores/debian-bootc-buildenv`, rebuilt monthly.

## Image content (`src/`)

Overlay trees whose paths mirror `/`, applied in stage order:
`debianpreinstall/`, `bootcpreinstall/`, `basepostinstall/`, `debianpostinstall/`,
`nvidiapreinstall/`, and `buildisopreinstall/` (ISO only). They carry the APT
configuration, the OSTree layout, autoupdate and signature policy, the network
and locale defaults, and the installer's `recipe.json` plus its generator.

## Continuous integration

`.github/workflows/pipeline.yml` is a thin caller: it declares triggers
(push to `main` ignoring `docs` and `**.md`, a monthly `0 4 1 * *` full rebuild,
`workflow_dispatch`) and concurrency, then calls
`DaemonCores/DaemonCores-CI/.github/workflows/full-pipeline.yml`. Dispatch inputs:
`update_base`, `rebuild_env`, `run_debs`, `run_iso`, `only_deb`.

Per image variant the shared `bootc-build.yml` computes an input hash, builds
with Podman, installs the image to a virtual disk, boots it under QEMU/KVM with
UEFI firmware, runs `workflows/tests.yml` over SSH, and pushes and signs only
after the tests pass. Every runtime test must declare a `diag` command; the
shared manifest checker rejects incomplete definitions.

Images carry a cosign signature policy: hosts require this repository's signature
for `ghcr.io/daemoncores/debian-bootc`. Module signing is `both` by default
(`config.yml`), which behaves as `sign`; enforcement is an install-time kernel
argument chosen by `bootc-installer`, not a second image.

## Local entry points (`Makefile`)

| Target | Effect |
| --- | --- |
| `make admission` | Creates `.venv`, installs ruff, yapf, docformatter, mypy, basedpyright, pydoclint, bandit, pytest, pyyaml. `shellcheck`, `shfmt`, `hadolint` and `yamllint` are system tools the targets require. |
| `make check` (alias `lint`) | `check-py`, `check-shell`, `check-containerfile`, `check-yaml`, `check-shared` — the last one runs the shared checks from a `DaemonCores-CI` checkout. |
| `make test` | `pytest -q tests/unit tests/integration` (19 test modules), the test-manifest checker, `gen-recipe.py` syntax and ruff. |
| `make docs` / `docs-check` | Regenerates `docs/reference/` via `gen_docs.py`; `--check` fails when a page is stale, `check_docs.py` resolves every `[src: file: path:LINE]` citation. |
| `make build-base` / `build` | Local base then image (`localhost/debian-bootc-base:latest`, `debian-bootc:local`). |
| `make e2e IMAGE=... [ARCH=...]` | Runs the boot tests against a local image with the CI harness. |

`make ci-repo` checks DaemonCores-CI out into `.ci/` and exports it as
`CI_REPO`; every shared script is invoked from there, never copied.

## Known gaps in the older pages

While verifying this page against the tree, two facts in
[Handoff-Architecture](Handoff-Architecture) are out of date and were left in
place rather than rewritten outside a handoff update:

- it lists `Containerfile.minimal`, which does not exist (the variants are
  `Containerfile`, `Containerfile.iso` and `Containerfile.bib`, all on
  `Containerfile.base`);
- it points the kernel inputs at `.ci/build-deb/kernel-shared/`, while the shared
  data now lives in `DaemonCores-CI/build-deb/kernel-shared/` and reaches the
  build through `CI_KERNEL_SHARED`.

Open engineering items are tracked in [Handoff-Known-Issues](Handoff-Known-Issues)
and `tech-debt/`; decisions in [Handoff-Decisions](Handoff-Decisions).
