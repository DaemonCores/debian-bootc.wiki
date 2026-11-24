# Image-test categories

The boot harness does not run the same checks on every image. It picks a **category** from the image tag, boots the image the way that category states, and runs only the tests that apply to it. When a CI log prints `Category: signed (tag latest, reference=1, secure_boot=1, kargs='module.sig_enforce=1')`, this page explains why. Everything is declared in `workflows/tests.yml`; the selection logic is `select_category` in `DaemonCores-CI/image-test/lib.sh`.

## How a tag becomes a category

1. The tag is taken without its `_<arch>` suffix (`latest_amd64` becomes `latest`).
2. Among the categories of the running architecture, those whose `suffix` ends the tag are kept, then only the **longest** suffix wins [src: file: workflows/tests.yml:18]. An empty suffix matches every tag, so it loses to any specific suffix such as `-4k`.
3. When several categories share the winning suffix, the image is **booted once per category**.
4. A category sets how the VM is booted (`secure_boot` 0 or 1) and the kernel arguments added at install (`kargs`). There is one kernel per architecture and page size: a category chooses enforcement through install-time kernel arguments, never through a second kernel package [src: file: workflows/tests.yml:35].

## The categories

| Category | Arch | Matches tags | Boot | Why it exists |
|----------|------|--------------|------|---------------|
| `signed` (**reference**) | amd64 | every plain tag | Secure Boot on, `module.sig_enforce=1` | The most complete and most secured image: the default install. |
| `unsigned-kernel` | amd64 | every plain tag | Secure Boot on, no `kargs` | What a user gets after unticking module-signature enforcement in the installer. |
| `signed` (**reference**) | arm64 | every plain tag except `-16k` | Secure Boot on, `module.sig_enforce=1` | Same as amd64, on UEFI arm64. |
| `unsigned-kernel` | arm64 | every plain tag except `-16k` | Secure Boot on, no `kargs` | Same as amd64. |
| `page-16k` | arm64 | tags ending in `-16k` | Secure Boot off | The opt-in 16 KB-page kernel image (Pi 5, RK3588) [src: file: workflows/tests.yml:57]. |

Each architecture has exactly one `reference` category [src: file: workflows/tests.yml:18].

## Which tests run where

- **Global tests** (no `category:` key) run **only on the reference category**, once per tag and architecture. That is the bulk of the manifest: bootc and ostree state, immutability of `/usr`, bootloader and shim staging, module signing, initramfs content, filesystems, podman, networking, SSH, and the rollback cycle before and after a reboot.
- **Category tests** list the categories they run on and run nowhere else:

  | Test | Runs on | What it checks |
  |------|---------|----------------|
  | booted with UEFI Secure Boot enforced | `signed`, `unsigned-kernel` | The `SecureBoot` EFI variable is 1, so the VM really booted the way the category says [src: file: workflows/tests.yml:213]. |
  | signed kernel enforces module signatures | `signed` | `/sys/module/module/parameters/sig_enforce` is `Y` [src: file: workflows/tests.yml:285]. |
  | unsigned-kernel variant does not enforce module signatures | `unsigned-kernel` | The same file is `N`: the `kargs` did their job [src: file: workflows/tests.yml:293]. |
  | arm64 carries both boot stacks | `signed`, `page-16k` (arm64) | GRUB, bootupd and the U-Boot tooling are all installed [src: file: workflows/tests.yml:321]. |

- An `arch:` key further restricts a test to `amd64` or `arm64`; a test whose architecture does not match is reported as SKIP, not FAIL [src: file: workflows/tests.yml:13].

So `unsigned-kernel` and `page-16k` are deliberately short runs: they only prove what makes them different from the reference.

## Reading a log

| Log says | Meaning |
|----------|---------|
| `Category: signed ... reference=1` | Full run: every global test plus the `signed` ones. |
| `Category: unsigned-kernel ... reference=0` | Short run: only the tests listing `unsigned-kernel`. |
| `Category: page-16k ... secure_boot=0` | Short run of a `-16k` tag, booted without Secure Boot. |
| `no category of tests.yml matches tag` | The manifest has categories but none fits the tag and architecture: the build fails. Add a category with the right `suffix`. |

## Adding a category

Add an entry to `categories:` with `name`, `arch`, `suffix`, `secure_boot` and optional `kargs`; keep exactly one `reference: true` per architecture. Then list the new name in the `category:` key of every test that must run on it. Every test needs a `diag` command or the harness fails the build [src: file: workflows/tests.yml:9].
