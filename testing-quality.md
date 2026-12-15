# Testing & quality

How debian-bootc is validated: build-time checks run inside each `.deb` build script and each Containerfile, and runtime tests run over SSH on a QEMU/KVM boot of every built image before it is pushed. The job graph that runs these checks lives in the shared `DaemonCores/DaemonCores-CI` reusable workflow; this repo only declares the inputs [src: file: .github/workflows/pipeline.yml:3].

<!-- kronn:section name="build-checks" curated="ai" owner="audit" audit="2026-10-18" -->
## Build & quality checks

| Check | Where / command | Scope | Blocking |
|-------|-----------------|-------|----------|
| Package build (compile) | `build:` script per package in `workflows/bootc-debs-builder/packages.yml`, run in the `-buildenv` image [src: file: workflows/bootc-debs-builder/packages.yml:12] [src: file: workflows/env.yml:5] | 14 manifest entries, 28 `.deb` packages once the `variants:` blocks (kernels, arm device modules, GPU userspace, overlay trees) are expanded [src: file: workflows/bootc-debs-builder/packages.yml:27] | Yes: the script runs under `set -euo pipefail` [src: file: workflows/bootc-debs-builder/packages.yml:35] |
| Per-package content checks | Inline `test -x` / `test -s` / `bash -n` assertions labelled `# Content check` [src: file: workflows/bootc-debs-builder/packages.yml:49] | 11 labelled checks (output deb non-empty, helpers executable, shared objects built, installer launcher and GResource bundle present) | Yes: when a rolling upstream does not build, CI keeps the last-good deb and opens an issue [src: file: .ci/build-deb/build-deb.sh:184] |
| Unit test (bootupd dpkg patch) | `cargo test --release --manifest-path /build/bootupd/Cargo.toml query_files_dpkg`, which must report at least 1 passed test [src: file: workflows/bootc-debs-builder/packages.yml:2102] | bootupd only | Yes [src: file: workflows/bootc-debs-builder/packages.yml:2379] |
| Signing key integrity | `sha256sum -c` against `BOOTC_GPG_SHA256` (derived from the `APT_GPG_KEY` secret) [src: file: Containerfile.base:54] [src: file: Containerfile.base:65] | Image build | Yes (image build fails) |
| Image build | `make build` (`Containerfile.base` first, then `Containerfile`) [src: file: Makefile:242] | Every root `Containerfile*` (`Containerfile.base`, `Containerfile`, `Containerfile.iso`; architecture × update-variant matrix) [src: file: docs/Handoff-Architecture.md:61] | Yes |
| bootc validation (lint) | Runs in the shared image workflow after the build [src: file: docs/Handoff-Architecture.md:67]; a second `/usr/lib/modules/<kver>/` fails it [src: file: Containerfile:231] | Every image | Yes |
| Runtime boot tests | `workflows/tests.yml`, run over SSH on a QEMU/KVM boot of the installed image [src: file: workflows/tests.yml:1] | 50 tests (46 before the rollback reboot, 4 after), see [Test suites](#test-suites) | Yes: a failing test blocks the push [src: file: workflows/tests.yml:3] |
| Test manifest integrity | The harness refuses to run if any test lacks `diag` [src: file: workflows/tests.yml:11] | `workflows/tests.yml` | Yes |
| Format / lint of shell, YAML, Python, Containerfiles | `make lint` (alias of `make check`): yapf, docformatter, ruff, mypy, basedpyright, pydoclint and bandit on the Python sources; shellcheck and shfmt on the shell sources; hadolint on the four Containerfiles; yamllint on `config.yml`, `packages.yml`, `env.yml` and `tests.yml`; then the shared checks [src: file: Makefile:159] | `PYTHON_SRCS` (`gen-recipe.py`, `nvidia-eula-stage`), `SHELL_SRCS` / `POSTINST_SRCS`, `CONTAINERFILES`, `YAML_SRCS` [src: file: Makefile:31] | Yes, via the `.github/workflows/lint.yml` caller of the shared DaemonCores-CI `lint.yml` (not yet run on GitHub) |
<!-- kronn:section:end -->

<!-- kronn:section name="test-infrastructure" curated="ai" owner="audit" audit="2026-10-18" -->
## Test infrastructure

| Layer | Runner | Config file | Runtime / version |
|-------|--------|-------------|-------------------|
| Local smoke checks | `make test` — pytest suites, manifest integrity, Python syntax, ruff [src: file: Makefile:202] | `workflows/tests.yml`, `PYTHON_SRCS` | Local, no container needed |
| Unit tests (pytest) | `make test-unit`: `tests/unit/` (13 files, 124 tests) covers `gen-recipe.py`, the `domain-set` / `ifupdown2-autoconf` boot scripts, `autoupdate`, `dc-gpu`, the install-parity of the bootc-installer path (test_install_parity), the installer helpers `mok-stage` and `nvidia-eula-stage`, `install-signature-policy`, the installer steps (system, locale and keyboard, GPU and module signature, automatic updates), the `kernel_apply_patches` CI helper and the `packages.yml` manifest consistency (sandboxed root, stub binaries) [src: file: tests/unit/test_shell_scripts.py:1] | `pyproject.toml` | Local, no container, no privilege |
| Integration tests (pytest) | `make test-unit` also runs `tests/integration/` (1 file, 5 tests): repository-specific checks of the image build context [src: file: tests/integration/test_build_context.py:1] | `pyproject.toml` | Local, no container; does not run `podman build` |
| Shared checks | `make check-shared` and `make docs-check` run the `DaemonCores-CI/scripts/` gates: docstring presence (`check_docstrings.py`), `workflows/tests.yml` manifest (`check_tests_manifest.py`), `COPY` sources, `.dockerignore` and `packages.yml` coherence (`check_build_context.py`), reference pages (`gen_docs.py --check`) and `[src: file: path:LINE]` citations plus relative links (`check_docs.py`) [src: file: Makefile:1] | `pyproject.toml` | Local and CI, no container; `CI_REPO` points at the DaemonCores-CI checkout |
| Local boot test (e2e) | `make e2e IMAGE=<ref> [ARCH=amd64]` runs `DaemonCores-CI/scripts/e2e-local.sh`, which drives the CI harness `image-test/image-test.sh` on a local image [src: file: Makefile:1] | `workflows/tests.yml` | Needs podman, sudo, apt-get and `/dev/kvm` on a Debian/Ubuntu host; `DaemonCores-CI` is fetched automatically into the untracked `.ci/` (override with `CI_REPO`) |
| Runtime image tests | DaemonCores-CI image workflow harness: `bootc install` to a virtual disk, QEMU/KVM + UEFI boot, then SSH [src: file: docs/Handoff-Architecture.md:68] | `workflows/tests.yml` (`boot_timeout: 60`, `reboot_timeout: 60`) [src: file: workflows/tests.yml:29] [src: file: workflows/tests.yml:32] | Debian 13 Trixie image under test [src: file: Containerfile.base:10]; arches amd64 and arm64 [src: file: workflows/tests.yml:13] |
| Rust unit test (bootupd) | `cargo test` inside the package build [src: file: workflows/bootc-debs-builder/packages.yml:2379] | `/build/bootupd/Cargo.toml` (upstream source, not in repo) | Rust via a checksum-verified rustup-init, minimal profile, default toolchain not pinned [src: file: workflows/env.yml:130] |
| Build-time content checks | Bash, `set -euo pipefail` [src: file: workflows/bootc-debs-builder/packages.yml:21] | `workflows/bootc-debs-builder/packages.yml` | `-buildenv` image built from `workflows/env.yml` [src: file: workflows/env.yml:5] |

Test-entry fields: `name`, `run` (pass on exit 0), `expect` (optional output match), `diag` (required), `arch` (`amd64`/`arm64`), `category` (block list of category names). The manifest's top-level `tests:` list runs before the rollback reboot and `reboot_tests:` runs after it [src: file: workflows/tests.yml:494]. The manifest's `categories` (one per tag suffix and arch: `signed`, `unsigned-kernel`, `page-16k`) each give the VM's `secure_boot` mode; tests without `category` are global and run only on the `reference` one. A gated test that does not match the current target reports SKIP, not FAIL [src: file: workflows/tests.yml:5-60].
Test-entry fields: `name`, `run` (pass on exit 0), `expect` (optional output match), `diag` (required), `arch` (`amd64`/`arm64`), `category` (block list of category names). The manifest's top-level `tests:` list runs before the rollback reboot and `reboot_tests:` runs after it [src: file: workflows/tests.yml:494]. The manifest's `categories` (one per tag suffix and arch: `signed`, `unsigned-kernel`, `uboot`) each give the VM's `secure_boot` mode; tests without `category` are global and run only on the `reference` one. A gated test that does not match the current target reports SKIP, not FAIL [src: file: workflows/tests.yml:5-60].
<!-- kronn:section:end -->

<!-- kronn:section name="test-suites" curated="ai" owner="audit" audit="2026-10-18" -->
## Test suites

All runtime suites are section groups in `workflows/tests.yml` (50 tests, each with a `diag`: 46 in `tests:` and 4 in `reboot_tests:`).

| Suite (section in `workflows/tests.yml`) | Tests | Gating |
|-------|-------|--------|
| bootc / ostree / immutability / service stability / automatic updates [src: file: workflows/tests.yml:63] | 13 | all targets |
| bootloader / secure boot [src: file: workflows/tests.yml:176] | 9 | 5 × `arch: amd64` (bootupd present and metadata, signed GRUB, shim, SB cert); 3 category tests: UEFI Secure Boot enforced on `signed` and `unsigned-kernel`, module-signature enforcement on `signed`, no enforcement on `unsigned-kernel`; arm64 boot stack (GRUB or U-Boot) on the `signed` and `page-16k` categories [src: file: workflows/tests.yml:239] |
| kernel / initramfs / dracut [src: file: workflows/tests.yml:250] | 4 | all targets |
| module signing (derived from the modules, adapts to the CI option) [src: file: workflows/tests.yml:261] | 4 | all targets; an unsigned module must be refused only when the build is signed |
| filesystems (btrfs) [src: file: workflows/tests.yml:372] | 2 | `arch: amd64` |
| podman [src: file: workflows/tests.yml:390] | 2 | `arch: amd64` |
| networking / repacked packages (includes the SSH host-key check) [src: file: workflows/tests.yml:403] | 7 | sshd: `arch: amd64`; the rest: all targets |
| first-boot tooling [src: file: workflows/tests.yml:451] | 2 | all targets |
| rollback preparation, pre-reboot [src: file: workflows/tests.yml:462] | 3 | all targets |
| post-rollback verification, after reboot [src: file: workflows/tests.yml:494] | 4 | all targets |

Build-time suites: 11 labelled content checks across the `packages.yml` build scripts, plus one `cargo test` (bootupd `query_files_dpkg`, at least 1 passing test) [src: file: workflows/bootc-debs-builder/packages.yml:2379].
<!-- kronn:section:end -->

<!-- kronn:section name="coverage" curated="ai" owner="audit" audit="2026-10-18" -->
## Coverage

- Current status: no code-coverage tooling. Coverage is behavioural: 50 runtime assertions on the booted image [src: file: workflows/tests.yml:62] and 11 build-time content checks per package [src: file: workflows/bootc-debs-builder/packages.yml:49].
- Target: no numeric target is defined. The test policy requires a runtime test with a `diag` for every change to boot, filesystem, networking or service behaviour [src: file: docs/AGENTS.md:15].
<!-- kronn:section:end -->

<!-- kronn:section name="untested" curated="ai" owner="audit" audit="2026-10-18" -->
## Untested components

- `bootc-finalize`, `policy-rc.d`: no unit tests. The former `firstboot-user-setup` helper tests were REPLACED by `tests/unit/test_install_parity.py` (one assertion per install step: user, root password, sudo, ssh policy, hostname, hosts bootstrap, locale, keyboard, wizard-remnant absence) [src: file: tests/unit/test_install_parity.py:1].
- `make e2e` has only been exercised up to its prerequisite check (no `/dev/kvm` in the dev container); the full boot path is validated by CI only.
- Installer ISOs (`Containerfile.iso`, `bootc-installer`): `workflows/tests.yml` has no installer/ISO test; the build only checks that the launcher and GResource bundle exist [src: file: workflows/bootc-debs-builder/packages.yml:2464].
- `fisherman`: no runtime test in `workflows/tests.yml` [src: file: workflows/bootc-debs-builder/packages.yml:2393].
- arm64 image: only the boot-stack test is arm64-specific [src: file: workflows/tests.yml:239]; bootloader, btrfs, podman and sshd tests are amd64-only. The other networking tests run on all targets.
- Raspberry Pi `.img` artifacts (`run_img_rpi`): no boot test in this repo [src: file: .github/workflows/pipeline.yml:44].
- Linux kernel and module `.deb`s: build-time existence checks only (`test -s` on the output deb) [src: file: workflows/bootc-debs-builder/packages.yml:382]; runtime checks cover the modules tree, module signing and btrfs loading [src: file: workflows/tests.yml:253].
<!-- kronn:section:end -->

<!-- kronn:section name="smoke-checks" curated="ai" owner="audit" audit="2026-10-18" -->
## Smoke checks (pre-commit)

```bash
# 1. Every runtime test has a diag and the manifest is well formed (the harness rejects it otherwise)
make check-shared

# 2. Syntax-check the installer recipe generator
python3 -m py_compile src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py

# 3. Local full-image build (amd64 host): builds Containerfile.base, then Containerfile
make build

# 4. bootc lint on the local image
podman run --rm debian-bootc:local bootc container lint

# 5. Package build inputs changed? Confirm they are declared under that package's sources/env
git diff --name-only -- workflows/bootc-debs-builder/
```

Sources: the build targets are from [src: file: Makefile:242]; the `diag` rule is from [src: file: workflows/tests.yml:9]; the `sources`/`env` hashing rule is from [src: file: workflows/bootc-debs-builder/packages.yml:7]. Command 4 is a local equivalent of the CI bootc validation step [src: file: docs/Handoff-Architecture.md:67].
<!-- kronn:section:end -->
