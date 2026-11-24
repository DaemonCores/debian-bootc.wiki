<!-- kronn:doc-version="1.0" -->
<!-- kronn:spec="https://github.com/DocRoms/Kronn/blob/main/docs/conventions/agents-md-format-v1.md" local="docs/conventions/agents-md-format-v1.md" -->
# AI agent context — Entry point

**Project:** debian-bootc — Debian 13 (Trixie) bootc/OSTree OS image built from Containerfiles with Podman, plus custom `.deb` packages (bootc, ostree, composefs, bootupd, GRUB, kernel), a signed APT repository, QEMU boot tests and installer ISOs, driven by the shared DaemonCores-CI GitHub Actions workflows.

## Project parameters

Set once during audit; apply to every `docs/` file.

- Working language: English (code comments, commit messages, identifiers).
- Documentation language: English. This governs new documentation only; preserve every existing document in its current language.
- Ticket language: English.
- Ticket IDs in code comments: not observed in the codebase. <!-- TODO: ask user -->
- Test policy: every change to boot, filesystem, networking or service behaviour adds a runtime test with a `diag` command to `workflows/tests.yml`, gated by `arch` when target-specific; tests run on a QEMU boot of the built image and a failure blocks the push. Local tooling in place: `make test` (pytest unit tests for Python and the ifupdown2 boot scripts, manifest checks) and `make e2e IMAGE=<ref>` (CI boot harness on a local image, needs `/dev/kvm`) — see [testing-quality](testing-quality). Still missing: build-level integration tests, see [quality-targets](conventions/quality-targets).

> **Rules:** Use the project parameters above; never force-translate an existing document. Update `docs/` after learning something new.
> **MCP:** No MCP server docs exist in this project yet (`docs/operations/mcp-servers/` is absent); if one is added later as `docs/operations/mcp-servers/<name>.md`, read it before calling that MCP tool.
> **Skills and Kronn resources index:** `kronn/INDEX.md` (no-op if the project has none published yet).

---

<!-- kronn:section name="anti-hallu" curated="ai" owner="audit" audit="2026-10-18" -->
## 0. Anti-Hallucination Protocol

Never state a non-trivial technical fact (paths, APIs, config, versions, behaviour) without proof — read the code, then `docs/`, then official docs, then ask; never guess. Cite every assertion as `[src: file: <path>:<line>]` or `[src: url: <url>]`; a citation that doesn't resolve is rejected as fabricated.

Full grammar and cascade: [agents-md-format v1](https://github.com/DocRoms/Kronn/blob/main/docs/conventions/agents-md-format-v1.md) (no local copy in this repo).
<!-- kronn:section:end -->

---

## 1. Context loading (mandatory)

**T0 — Router (always loaded):** [docs/AGENTS.md](AGENTS) (this file). Sufficient for trivial tasks.

**T1 — Routed context:** for a matching common task, load exactly the listed files.

| Task | Files |
|------|-------|
| Change the image (packages, config overlays) — `Containerfile`, `src/debianpreinstall/`, `src/bootcpreinstall/`, `src/debianpostinstall/`, `src/basepostinstall/` [src: file: CONTRIBUTING.md:40] | [architecture](Handoff-Architecture), [justifications](Handoff-Decisions) |
| Change build arguments, the kernel selection or the arm64 boot profile — `Containerfile`, `Containerfile.base` [src: file: Containerfile.base:10] | [building](building), [architecture](Handoff-Architecture) |
| Add/modify a custom `.deb` — `workflows/bootc-debs-builder/packages.yml` + its overlay dirs [src: file: workflows/bootc-debs-builder/packages.yml:1] | [architecture](Handoff-Architecture) |
| Add/fix a runtime boot test — `workflows/tests.yml` [src: file: workflows/tests.yml:1] | [architecture](Handoff-Architecture) |
| Installer ISO — `Containerfile.iso`, `src/buildisopreinstall/`, `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` [src: file: Containerfile.iso:28] | [architecture](Handoff-Architecture) |
| CI triggers / stage selection — `.github/workflows/pipeline.yml` [src: file: .github/workflows/pipeline.yml:71] | [architecture](Handoff-Architecture) |
| Versions and release channels (git flow: edge = green develop run, stable = green main run or by hand) — `.github/workflows/release.yml` [src: file: .github/workflows/release.yml:1] | [architecture](Handoff-Architecture) |

**T2 — Search:** if T1 does not cover the task, search `docs/` first and load at most 3 relevant files.

| Need | File |
|------|------|
| Documentation map | [Home](Home) |
| Repo structure | [architecture § Repository layout](Handoff-Architecture#repository-layout) |
| Build, test and publication flow (CI/CD) | [architecture § Build and test flow](Handoff-Architecture#build-and-test-flow) |
| Quality checks, test suites, coverage gaps | [testing-quality](testing-quality) |
| Design decisions and trade-offs (narrative) | [justifications](Handoff-Decisions) |
| Intentional choices + what NOT to do (table) | [decisions](Handoff-Decisions) |
| Coding conventions per language | [coding-rules](coding-rules) |
| Target tooling, conventions and tests (declared, not yet implemented) | [quality-targets](conventions/quality-targets) |
| Folder tree, entrypoints, generated files | [repo-map](repo-map) |
| Build artifacts, CI stages, diagrams | [architecture/overview](Handoff-Architecture) |
| Build/deploy/log commands, troubleshooting | [debug-operations](operations/debug-operations) |
| Known tech debt | [inconsistencies-tech-debt](Handoff-Known-Issues) |
| Project terms and abbreviations | [glossary](glossary) |
| Build arguments, local builds, kernel, embedded boards | [building](building) |
| Contribution, commit and PR conventions | the repository-root `CONTRIBUTING.md` |
| Security reporting | the repository-root `SECURITY.md` |

If T0–T2 are insufficient, state which additional file you need and why. Never load every file.

`docs/reports/` (not present yet) holds dated audit snapshots when created; it is excluded from T0–T2 routing — read a report only when a task names it.

---

## 2. DO NOT (critical)

- **Add a package build input without declaring it** in that package's `sources`/`env` in `packages.yml` — only declared paths and env are hashed, so the content cache would reuse a stale `.deb` [src: file: workflows/bootc-debs-builder/packages.yml:7] [src: file: CONTRIBUTING.md:57].
- **Install Debian's stock kernel** (`linux-image-amd64`/`linux-image-arm64`) in an image — use `linux-image-${KERNEL_VARIANT}-${ARCH}` from the custom deb; a second `/usr/lib/modules/<kver>/` fails bootc lint [src: file: Containerfile:48].
- **Add a test to `workflows/tests.yml` without a `diag` command** — the harness fails the build if any test lacks one [src: file: workflows/tests.yml:9].
- **Change the APT signing key URL or default digest anywhere but `Containerfile.base`** — it is the only place that verifies the digest for every image (the CI passes `BOOTC_GPG_SHA256` and `BOOTC_APT_URL` as build arguments to the base build) [src: file: Containerfile.base:53] [src: file: Containerfile.base:54].
- **Pin `debian:trixie` to a digest** — left unpinned on purpose for automatic security updates [src: file: Containerfile.base:8].
- **Add job logic to `.github/workflows/pipeline.yml`** — it is a thin caller; the job graph lives in `DaemonCores/DaemonCores-CI` [src: file: .github/workflows/pipeline.yml:3].
- **Guess** when info is missing — say `NOT_FOUND` and ask the user.
- **Invent file paths** — if you don't know where code goes, check [architecture § Repository layout](Handoff-Architecture#repository-layout) or ask.
- **Guess tool versions** — if prerequisites are not filled below, ask.
- **Guess languages or frameworks** — check § 6 Stack.
- **Edit auto-generated files** — if a file is marked as generated (e.g., types exported from another language), never edit it by hand.
- **Load all T2 files at once** — max 3, pick what you need.
- **Modify business code** when the task is only about project documentation — edit `docs/` only.
- **Skip the test policy** — see § Project parameters above and § 4.

---

## 3. Prerequisites

| Requirement | Detail |
|-------------|--------|
| Container build tool | Podman with `--format docker` [src: file: README.md:118] |
| Host architecture for local full-image build | amd64 [src: file: README.md:114] |
| Local build command | `podman build --format docker --build-arg PRODUCT_NAME="debian bootc" -f Containerfile -t debian-bootc:local .` [src: file: README.md:118] |
| Network access | Build fetches the signing key and packages from `https://daemoncores.github.io/debian-bootc/<channel>` (edge, stable or security; the local-build default is stable) [src: file: Containerfile.base:70] |
| Image build args | `ARCH`, `BOOT_PKG`, `FIRMWARE_PKGS`, `KERNEL_VARIANT` [src: file: Containerfile:58] — see [building](building) |
| Package builds | Run in CI inside the `ghcr.io/<owner>/<repo>-buildenv` image defined by `workflows/env.yml` [src: file: workflows/env.yml:5] |
| CI secrets | `PAT_SECRETS` (required for generation), optional `PAT_PKG`; `APT_GPG_KEY`, `SB_SIGNING_KEY`, `SB_SIGNING_CERT` and the cosign and module keys are generated [src: file: README.md:143] |

---

## 4. Constraints

- If no command output: ask user to paste it.
- Pushes touching only `docs/**` or `**.md` do not trigger the build pipeline [src: file: .github/workflows/pipeline.yml:20]; `docs/` is the wiki (direct symlink), updated in the same commit as the change (pre-commit docs gate).
- Architecture-specific tests must keep their `arch:` (`amd64`/`arm64`) gate [src: file: workflows/tests.yml:13] [src: file: CONTRIBUTING.md:59].
- amd64 is the current installation target; arm64 is still being validated [src: file: README.md:74]. CI has been broken since arm64 support work started; arm64 is not functional yet [src: user:maintainer:2026-10-18: disc-dc54c008].
- Commits: concise imperative, Conventional Commit prefixes encouraged [src: file: CONTRIBUTING.md:64].

### Test policy

See the Test policy parameter above (§ Project parameters). Test manifest: `workflows/tests.yml` [src: file: workflows/tests.yml:1]; flow: [architecture § Build and test flow](Handoff-Architecture#build-and-test-flow).

---

## 5. Source of truth

| What | File(s) |
|------|---------|
| Project documentation | `docs/` |
| Image definition | `Containerfile` [src: file: Containerfile.base:10] |
| Installer ISO image | `Containerfile.iso` [src: file: Containerfile.iso:28] |
| Custom `.deb` manifest (names, deps, versions, build scripts) | `workflows/bootc-debs-builder/packages.yml` [src: file: workflows/bootc-debs-builder/packages.yml:13] |
| Package build toolchain image | `workflows/env.yml` [src: file: workflows/env.yml:15] |
| Runtime boot tests | `workflows/tests.yml` [src: file: workflows/tests.yml:34] |
| Kernel base config | `kernel/config` [src: file: workflows/bootc-debs-builder/packages.yml:77] |
| Kernel module selection per target | `kernel/modules/{rk3588,rpi3,rpi4,rpi5,rk3566,rk3399,h616,imx8m,mt8183}` (device), arch options folded into `kernel/config` (`# arm64 built-in` / `# amd64 built-in` sections) [src: file: workflows/bootc-debs-builder/kernel-src/modules/embeded/rpi3.cfg:1] |
| Module signing default | `config.yml` [src: file: config.yml:11] |
| Image APT source for the bootc repo | `src/bootcpreinstall/etc/apt/sources.list.d/debian-bootc.sources` [src: file: Containerfile:65] |
| Installer recipe (image list) | `src/buildisopreinstall/etc/bootc-installer/recipe.json`, regenerated by `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py:2] |
| CI entry point | `.github/workflows/pipeline.yml` [src: file: .github/workflows/pipeline.yml:71] |

---

## 6. Stack

| Technology | Version | Role |
|------------|---------|------|
| Debian | 13 Trixie (`debian:trixie`, unpinned) [src: file: Containerfile.base:10] | Base OS for images and build env |
| bootc | latest upstream release, resolved by CI [src: file: workflows/bootc-debs-builder/packages.yml:2312] | Bootable container tooling (built from source) |
| OSTree | latest upstream release, resolved by CI [src: file: workflows/bootc-debs-builder/packages.yml:2236] | Immutable OS deployment |
| composefs (libcomposefs) | latest upstream release, resolved by CI [src: file: workflows/bootc-debs-builder/packages.yml:2182] | Root filesystem integrity |
| bootupd | latest upstream release, resolved by CI [src: file: workflows/bootc-debs-builder/packages.yml:2102] | Bootloader updates |
| GRUB (BLS-capable, signed) | 1+2.12+9+fedora44 [src: file: workflows/bootc-debs-builder/packages.yml:1621] | EFI bootloader (amd64/arm64) |
| bootc-installer | 3.0.0+git0290d4f+bootc8 [src: file: workflows/bootc-debs-builder/packages.yml:2464] | Installer for ISOs |
| fisherman | 0.3.0+git4dc8f1c+bootc1 [src: file: workflows/bootc-debs-builder/packages.yml:2393] | Go tool packaged as `.deb` (requires Go ≥ 1.22) [src: file: workflows/bootc-debs-builder/packages.yml:2416] |
| Rust | rustup minimal profile, rustup-init pinned with checksums, default toolchain unpinned [src: file: workflows/env.yml:130] | Builds bootc/bootupd |
| Podman | unpinned [src: file: README.md:118] | Image build |
| GitHub Actions (DaemonCores-CI reusable `full-pipeline.yml@main`) | `@main` [src: file: .github/workflows/pipeline.yml:71] | CI/CD: debs, APT repo, images, boot tests, cosign, ISOs |
| bootc-image-builder | unpinned [src: file: Containerfile.iso:5] | Converts image to ISO |
| Python 3 | unpinned [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py:1] | Installer recipe generation |

---

## 7. Code placement

New code placement: see [architecture § Repository layout](Handoff-Architecture#repository-layout).

---

## 8. Code generation

- Search repo for similar implementations first.
- Use [architecture § Repository layout](Handoff-Architecture#repository-layout) for file placement.
- Missing/ambiguous info → say `NOT_FOUND`, ask. Never guess.
- Large refactor needed → record it as a new file under `docs/gotchas/` (create the folder if absent) and tell the user.
- **Follow the test policy** — see § 4.
- After task: update `docs/` if you learned something non-obvious. Prefer the agent-writable subfolders: `docs/conventions/`, `docs/gotchas/`, `docs/architecture/`, `docs/operations/`.
- `docs/AGENTS.md` sections use `owner="audit"` or `owner="human"` (legacy `curated="human"` remains protected). Never rewrite a human-owned section in a full or partial audit; re-audits put the proposed change in a dated diff under `docs/reports/`.

---

## 9. Multi-agent config

Redirectors at the project root: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.kiro/steering/instructions.md`, `.vibe/instructions.md`, `.cursorrules`, `.cursor/rules/repo-instructions.mdc`, `.github/copilot-instructions.md`, `.windsurfrules`, `.clinerules`.

Redirectors are stubs pointing to [docs/AGENTS.md](AGENTS); all content lives in `docs/`.

---

## 10. Last updated

Project documentation last reviewed: **2026-10-18**.
