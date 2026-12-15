# ISO installer build model

Research note for : can `apt2ostree` install with apt onto an existing image the way `dnf` is used in Universal Blue, and can the image installed to disk be the clean base image (no installer "dirty" layer) with what is stored on the ISO? Every load-bearing claim carries a source. Citations follow the project grammar — `[src: url: ...]`, `[src: file: <path>:<line>]`.

## Question 1 — apt2ostree: an apt installer on an existing image?

**Answer: no.** `apt2ostree` is not a package-layering tool. Its own README defines it as a builder of images from scratch:

> "performs the same task as debootstrap/multistrap but the output is an ostree tree rather than a rootfs in a directory"
> [src: url: https://github.com/stb-tester/apt2ostree]

Its pipeline never takes a base image as input. It starts from a package list:

> "From a list of packages we perform dependency resolution and generate a "lockfile" that contains the complete list of all packages."
> [src: url: https://github.com/stb-tester/apt2ostree]

The stages are: a modified aptly produces the lockfile, ninja unpacks the listed `.deb`s into an ostree tree (stage 1) and runs `dpkg --configure -a` in a chroot on that tree (stage 2) [src: url: https://github.com/stb-tester/apt2ostree]. A third-party walkthrough of the tool describes the same pipeline and adds a maintenance warning: several README commands were wrong, and the author of the article never completed the restore-from-ostree stage [src: url: https://zenn.dev/hodagi/articles/35b3bba39cd113]. The project carries no release or CI story promising stability; its README's provenance section points to 2018 mailing-list discussions [src: url: https://github.com/stb-tester/apt2ostree].

Consequence for the wanted design ("integrate apt2ostree into the 2 official images", "install the installer programs in the ISO after image setup"): `apt2ostree` could only rebuild an image from a package list it bootstraps itself. It cannot take the published base image as input and apt-install additional packages onto it, so it cannot serve the goal.

## Question 2 — the Universal Blue model, and its apt equivalent

Universal Blue builds derived images by picking a base with `FROM` and running the package manager at container build time:

> "To choose a base image, simply modify the line in the container file starting with `FROM`"
> — the base "will be the image your image derives from, and is your starting point for modifications" [src: url: https://github.com/ublue-os/image-template]

The template's `build_files/build.sh` — "is called from your Containerfile", "the best place to install new packages" [src: url: https://github.com/ublue-os/image-template] — does exactly that:

```
dnf5 install -y tmux
```
[src: url: https://raw.githubusercontent.com/ublue-os/image-template/main/build_files/build.sh]

The bootc documentation states this is the intended model for both package managers generically:

> "the default usage of package managers such as `apt` and `dnf` will be at container build time"
> [src: url: https://raw.githubusercontent.com/containers/bootc/main/docs/src/bootc-package-managers.7.md]

So the apt equivalent of "how dnf works in ublue" is a Containerfile `FROM <base image>` plus `RUN apt install ...` — the base image must carry apt, which ours does (APT sources and the project GPG key are part of the base, see [building](building)).

## Question 3 — installing the clean base from an ISO (no dirty layer)

**Answer: yes, supported upstream.** The ISO builder treats the live environment and the on-disk install as two separate container references:

- The live environment: the container image is converted to a squashfs filesystem and put into `/LiveOS/squashfs.img` in the ISO [src: url: https://osbuild.org/docs/developer-guide/projects/image-builder/advanced/bootc/isos/].
- The on-disk install: an optional payload flag embeds a second container — copied from the host's container storage into `/var/lib/containers/storage` of the ISO squashfs — and the install then uses that local store; without that flag the installer pulls the image from the registry at install time (net-install) [src: url: https://osbuild.org/docs/developer-guide/projects/image-builder/advanced/bootc/isos/].

The current flag name is `--installer-payload-ref`, help string "bootc installer payload ref"; the upstream CLI source mentions a former `--bootc-installer-payload-ref` alias that is no longer implemented [src: url: https://raw.githubusercontent.com/osbuild/image-builder/main/cmd/image-builder/bib_cmd.go]. The upstream docs page still uses the pre-rename name [src: url: https://osbuild.org/docs/developer-guide/projects/image-builder/advanced/bootc/isos/], so the binary's `--help` stays the reference — a rename that drifts past `:latest` fails the CI ISO job visibly.

## Re-probe of Question 1 (owner order, 2026-11-03) — closed by reject, code-level

The owner decision closing on the NVIDIA user-space at install ("no
pre-baked user-space, no separate image") reopened the `apt2ostree`
question. The current upstream master (`d5c3108`) was cloned and read, not
just the README: the tool is a library whose only image stage is
`image_from_lockfile()` (`apt2ostree/apt.py:560`, reached from
`apt2ostree/apt.py:424`) — the input is the aptly lockfile; the build tree
is an EMPTY ostree repo the caller inits (`README.md:114-116`); no code
path accepts an existing deployment/stateroot/commit (apt2ostree/ostree.py
is a named tuple over the build repo's ref name). The from-scratch-only
verdict holds at code level.

Consequence for the install-time role: the premise stays unachievable, and
the honest alternatives (dpkg --root of the shipped user-space debs at
install; an install-time derived-image build; first-update pull) now sit
in GPU-Support.md, waiting for the owner arbitration (the bootc lane
stopped there). The gpu-*-nvidia MODULE debs are unaffected — the open
modules are MIT and delivered by the module-set mechanism.

Decision recorded in [Handoff-Decisions](Handoff-Decisions) .

## Re-probe re-opened by owner (2026-11-04) — apt2ostree as the NVIDIA derive engine

The owner arbitration of 2026-11-04 re-opens the apt2ostree question: it is
the dependency of the NVIDIA install flow (the proprietary user-space pulled
at install), the "closed by reject" rows are invalid. What the upstream code
now supports, read at `d5c3108`:

- `apt2ostree/apt.py:414` `build_image(..., unpack_only=True)` composes an
  ostree ref from ANY lockfile without the bootstrapping stage, and
  `apt2ostree/ostree.py:15-27` (`ostree_combine`) layers multiple refs with
  `ostree commit --tree=ref=A --tree=ref=B`; `apt2ostree/ostree.py:31-45`
  (`file_into_ostree`) adds a directory on top of a ref.
- The only image stage still has no established-deployment input, but the
  base deployment ref can be pulled into the build repo (plain
  `ostree pull-local`) and included in the combine: the derived deployment =
  base tree + NVIDIA user-space debs layer, dpkg metadata merged by the tool's
  rules (`apt.py:171-269`).

Proven by the local chain (no GPU, no network NVIDIA): dummy base ref
`os/base` + xz debs (sha256-pinned lockfile) through the upstream ninja rules
produced `install/nvidia/gpu-gaming-nvidia/derived` in the base repo carrying
both trees and the NVIDIA-only dpkg `info/*` merge.

Documented gaps of the compose model (exact):
- `README.md:261-263`: one repository per lockfile — the NVIDIA debs are
- `README.md:254-256`: one repository per lockfile — the NVIDIA debs are
  their own lockfile pass, layered on the base ref by the combine.
- The `dpkg/status` file conflict yields to the base tree (the combine puts
  the NVIDIA layer first); the NVIDIA debs are registered to dpkg by the
  `install` lane (`dpkg --root=<target> -i`), not by the compose.
- The upstream stage-2 configure (`dpkg --configure -a` via sudo bwrap,
  `apt.py:275-319`) is not run; ldconfig triggers and maintainer scripts of
  the NVIDIA debs stay unconfigured in the composed tree.

Wired in `gpu-set-stage.py` (`DC_GPU_DERIVE_ENGINE=apt2ostree`): the base
reference form is `ostree:<repo>#<ref>`; the tool is fetched at live-build by
the `Containerfile.iso` `apt2ostree-fetch` step (pin `d5c31086...`, upstream
`stb-tester/apt2ostree`, never hosted by us — no licence redistribution).

Decision recorded in [Handoff-Decisions](Handoff-Decisions) .

## Resolution here

- `apt2ostree` is dropped: it was never an "install with apt onto an image" tool, so the premise is unachievable and no integration of it can exist.
- The ublue-equivalent mechanism is what the repo already uses: `Containerfile.iso` derives `FROM` the official base image (`Containerfile.iso:31`, default `ghcr.io/daemoncores/debian-bootc:latest_${ARCH}` at `Containerfile.iso:30`) and adds the installer stack with `apt install` (`Containerfile.iso:61`).
- The dirty-layer goal is what `--installer-payload-ref` delivers offline: the ISO workflow passes `--installer-payload-ref "${PAYLOAD}"` (`workflows/iso-builder.yml:160` in DaemonCores-CI) so the image written to disk is the clean base, while the live environment carries the installer; the net-install builds omit the flag (`workflows/iso-builder.yml:157`).
- Net effect, matching the original intent of /: the image stored on the ISO and the image installed are the official base, the installer layer exists only inside the live environment.

Decision recorded in [Handoff-Decisions](Handoff-Decisions) .

## Sources

- apt2ostree README — https://github.com/stb-tester/apt2ostree
- apt2ostree walkthrough (pipeline detail, caveats) — https://zenn.dev/hodagi/articles/35b3bba39cd113
- Universal Blue image template — https://github.com/ublue-os/image-template
- Universal Blue build script — https://raw.githubusercontent.com/ublue-os/image-template/main/build_files/build.sh
- bootc package-manager integration — https://raw.githubusercontent.com/containers/bootc/main/docs/src/bootc-package-managers.7.md
- image-builder (bootc-image-builder successor) ISO docs — https://osbuild.org/docs/developer-guide/projects/image-builder/advanced/bootc/isos/
- upstream CLI source, flag declarations — https://raw.githubusercontent.com/osbuild/image-builder/main/cmd/image-builder/bib_cmd.go