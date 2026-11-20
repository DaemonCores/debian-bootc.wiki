# Handoff — known issues

> NOTE 2026-11-04 (owner L12): `firstboot-user-setup` — and every audit row
> citing it below — is REMOVED from the repo: the tty1 wizard is replaced by
> the bootc-installer install-time system step (Handoff-Changes 2026-11-04).
> The rows below are kept as the audit record of the day of the audit.

- **+bootcN bumps escape stale CDN caches**: an identical package
 version can be served stale (+bootc7 learned this); any repack whose
 content changed without a version change must bump the suffix.
- **ifupdown2 probe hook placement** has already been reworked three
 times (dpkg conflict in `/usr/lib/ifupdown2`, `/dev/null` hook
 refused, executable no-op finally shipped in `/usr/sbin`) — treat
 any packaging path change of the hook as a dpkg-conFLICT risk.
- **SSH host keys depend on ostree-remount**: ordering was fixed via
 the `After=ostree-remount.service` drop-in and boot-time `/etc/ssh`
 creation; regressions show up as missing host keys, not as a failed
 boot.
- **Docs line citations break on manifest edits**: pages quoting
 `packages.yml` line numbers shift with any manifest change — the
 pre-commit docs gate and the citation-refresh commits
 (`b9379e0`) exist because this bit repeatedly.
- **Boot/reboot SSH timeouts** are tight by design (60s/60s after
 `bfe4f82`); a slow runner flaking a test is a timeouts question
 before a code question.
- **`docs/` is the wiki**: the kronn-generated reference pages now live
 as wiki pages (folded 2026-10-29); citations re-anchored. There is no
 second docs tree to drift against — update wiki pages in place.
- **Deb helper coverage gaps** (shared with DaemonCores-CI):
 `deb_helpers.sh` does not re-verify rewritten versions nor
 EXTRA_EXEC exec bits; `manifest-expand` does not substitute
 `{variant}` inside `deb-glob`.

## Audit and tech-debt record (formerly docs/inconsistencies-tech-debt.md)

Index of technical-debt findings for debian-bootc. Each row links to a detail file under [`tech-debt/`](tech-debt/). Last full audit: 2026-10-18 (first audit, so no prior TDs to reconcile).

## Outdated prerequisites

| Component | Pinned in repo | Reality (checked 2026-10-18) | Source |
|---|---|---|---|
| bootupd, bootc, ostree, composefs | latest upstream release, resolved by the CI at each build (`track:` in `packages.yml`) | the last-good published deb is kept when the latest release does not build | `workflows/bootc-debs-builder/packages.yml` |
| Debian base | `debian:trixie` (Debian 13, moving tag) | current Debian stable | `Containerfile:5` |
| Shared CI workflows | `DaemonCores-CI ...@main` | moving branch, no version | `.github/workflows/pipeline.yml:71` |

Upstream releases come from `https://api.github.com/repos/<owner>/<repo>/releases/latest` for bootc-dev/bootc, ostreedev/ostree, coreos/bootupd and composefs/composefs.

## Baseline checklist results

**Containerfiles** (`Containerfile`, `Containerfile.minimal`, `Containerfile.iso`):
- `USER <non-root>`: absent, by design and not a finding. These are bootc OS images (`LABEL containers.bootc=1`, `Containerfile:14`) booted as a root filesystem with systemd as PID 1, not app containers, and the runtime user is created at install by the bootc-installer system step (2026-11-04, owner L12: the wizard deb is removed from the image).
- `display_errors` / `opcache`: N/A, no PHP.
- `HEALTHCHECK`: explicitly `HEALTHCHECK NONE` with a stated reason (`Containerfile:201-202`, `Containerfile.minimal:291`, `Containerfile.iso:111`). OS images have no runtime container healthcheck, so this is satisfied.
- `--no-install-recommends`: missing on the main package install (`Containerfile:101`) → [TD-20261018-full-image-install-recommends](tech-debt/TD-20261018-full-image-install-recommends). `rm -rf /var/lib/apt/lists/*` is satisfied globally by the `DPkg::Post-Invoke` hook (`src/debianpreinstall/etc/apt/apt.conf.d/99-apt-clean:1`).
- Base image pinning: moving tags (`Containerfile:5`, `Containerfile.minimal:68`, `Containerfile.iso:28`) → [TD-20261018-unpinned-base-images](tech-debt/TD-20261018-unpinned-base-images).
- `ADD <remote-url>`: verified absent. The APT key is fetched with `wget` and checked with `sha256sum -c` (`Containerfile:76-80`).
- Secrets via `ARG`: verified absent. The ARGs are arch/package selectors, a public key digest, `PRODUCT_NAME`, `IMAGE_REGISTRY` and `KERNEL_CMDLINE_SERIAL`.

**docker-compose**: N/A, no compose file in the repo.

**CI** (`.github/workflows/pipeline.yml`, `.github/workflows/docs-wiki-sync.yml`):
- `StrictHostKeyChecking=no`: verified absent in this repo.
- Quality gate before publish: delegated to the shared workflow. `workflows/tests.yml:1-3` states that a failing QEMU test blocks the push, and the shared `bootc-build.yml` confirms it: the "Boot-test the image" step runs before "Push" in the same job, so a test failure stops the push (installer `iso` tag excepted, lint-only) [src: url: https://github.com/DaemonCores/DaemonCores-CI/blob/main/.github/workflows/bootc-build.yml].
- `pull_request_target`: verified absent. The only triggers are push, schedule and workflow_dispatch (`.github/workflows/pipeline.yml:18-27`).
- Pinned action versions: the shared workflows are pinned to the moving `@main` branch → [TD-20261018-reusable-workflow-main-ref](tech-debt/TD-20261018-reusable-workflow-main-ref).
- CI secret sourcing: Not evaluated safely (requires Kronn's local secret scanner). Safe signal: neither workflow file references `secrets.` directly; both use `secrets: inherit`.

**`.env*` files**: none tracked (`git ls-files -- '*.env*' '.env*'` is empty). `.env` and `.secrets` are git-ignored (`.gitignore:11-12`) and docker-ignored (`.dockerignore`).

**Web project**: N/A, no HTML templates (the repo is Containerfiles, YAML, shell and one Python script).

**Community standards** (OSS intent: LGPL-2.1 `LICENSE` and a public GitHub remote):
- `LICENSE`: present (LGPL-2.1).
- README description: present (`README.md:18`).
- Issue templates: present (`.github/ISSUE_TEMPLATE/bug_report.yml`, `feature_request.yml`).
- PR template: not in this repo. It is inherited from the org-level `DaemonCores/.github` repo, which ships `PULL_REQUEST_TEMPLATE.md` [src: url: https://github.com/DaemonCores/.github].
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`: present at the repo root.

**Repository hygiene**: no tracked package-manager caches, runtime DB/log/dump files or generated review outputs (`git ls-files --cached` checked). `scripts/__pycache__/` exists locally but is untracked, so it is not flagged.

## Current list

| ID | Area | Severity | Status | Summary |
|---|---|---|---|---|
| [TD-20261018-ssh-host-keys-baked-in-image](tech-debt/TD-20261018-ssh-host-keys-baked-in-image) | Security | High | **Fixed** | openssh-server postinst bakes host keys into the image; all deployments share the same private key |
| [TD-20261018-dhcp-domain-unsanitized-sed](tech-debt/TD-20261018-dhcp-domain-unsanitized-sed) | Security | Medium | **Fixed** | DHCP domain is interpolated unescaped into root sed on `/etc/hosts` (`domain-set:32-36`) |
| [TD-20261018-reusable-workflow-main-ref](tech-debt/TD-20261018-reusable-workflow-main-ref) | CI | Medium | Verified in source | Shared workflows called `@main` with `secrets: inherit` and id-token write |
| [TD-20261018-unverified-build-downloads](tech-debt/TD-20261018-unverified-build-downloads) | Security | Medium | Verified in source | yq/gh `latest`, `curl \| sh` rustup, ostree tarball without checksum |
| [TD-20261018-hardcoded-public-dns](tech-debt/TD-20261018-hardcoded-public-dns) | Other | Medium | **Fixed** | ifupdown2 autoconf forces Cloudflare/Google DNS on every host |
| [TD-20261018-unpinned-base-images](tech-debt/TD-20261018-unpinned-base-images) | Infra | Low | Verified in source | `FROM debian:trixie` / `:latest_<arch>` without digest (documented trade-off) |
| [TD-20261018-full-image-install-recommends](tech-debt/TD-20261018-full-image-install-recommends) | Infra | Low | Verified in source | `Containerfile:101` installs ~50 packages with Recommends |
| [TD-20261018-bootc-stack-behind-upstream](tech-debt/TD-20261018-bootc-stack-behind-upstream) | Backend | Low | Verified in source | bootupd/bootc/ostree pins trail upstream; no automated bump |
| [TD-20261018-domain-set-dead-reset-branch](tech-debt/TD-20261018-domain-set-dead-reset-branch) | Backend | Low | **Fixed** | Unreachable `resetdomaine` writes `${HOSTS}` (whole file) instead of `${HOST}` |
| [TD-20261018-swallowed-errors-ostree-migration](tech-debt/TD-20261018-swallowed-errors-ostree-migration) | Infra | Low | **Fixed** | `&& cp ... \|\| true &&` swallows mkdir failures in the ostree layout phase |
| [TD-20261018-installer-catalog-arch-bootloader](tech-debt/TD-20261018-installer-catalog-arch-bootloader) | Other | Low | Verified in source | gen-recipe.py offers both arches on every ISO and hardcodes `grub2` |
| [TD-20261018-config-and-comment-drift](tech-debt/TD-20261018-config-and-comment-drift) | Docs | Low | **Fixed** | `config.yml` comment says default `nosign` while the value is `both`; minimal header names the wrong kernel package |
| [TD-20261018-orphan-polkit-rule-copy](tech-debt/TD-20261018-orphan-polkit-rule-copy) | Other | Low | **Fixed** | Duplicate polkit rule under `/etc/rules.d/`, which polkit never reads |

## Dimension coverage

| Dimension | Outcome | Evidence / reason |
|---|---|---|
| Dependencies | findings | bootc stack pins behind upstream (`workflows/bootc-debs-builder/packages.yml:1185`, `:1404`, `:1472`); moving base tags (`Containerfile:5`) |
| Security | findings | unsanitized DHCP domain in sed (`workflows/bootc-debs-builder/ifupdown2/usr/sbin/domain-set:32-36`); `@main` + `secrets: inherit` (`.github/workflows/pipeline.yml:71`, `:84`); unverified downloads (`workflows/env.yml:74-102`, `workflows/bootc-debs-builder/packages.yml:1343-1175`). Also reviewed and found sound: the wizard input validation and `chpasswd` via printf (file REMOVED 2026-11-04; the install path successors are `valid_root_password` + fisherman `SetRootPassword`), APT key digest check (`Containerfile:76-80`), and the live polkit rule scoped to `org.tunaos.Installer` |
| Code quality | findings | dead/buggy `resetdomaine` (`domain-set:44-58`); `\|\| true` precedence (`Containerfile:179`, `Containerfile.minimal:267`); orphan polkit rule copy. `packages.yml` is 1713 lines, but it is a declarative per-package manifest, not a god-file |
| Scalability | N/A: no long-running service, request path, DB or queue in this repo | Output is OS images and `.deb` packages; the only runtime code is one-shot boot scripts (`bootc-finalize`, `ifupdown2-autoconf`, `domain-set`, `firstboot-user-setup`) |
| Maintainability | findings | hand-synced duplicate phases (`Containerfile.minimal:258`); `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` has no tests and hardcodes arch/bootloader (`src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py:33`, `:51`). Runtime tests exist (`workflows/tests.yml`, 42 `- name:` entries) |
| Accessibility (a11y) | N/A: no web UI or library API in this repo | The only interactive surface is the whiptail TTY wizard (`firstboot-user-setup:82-117`); the GTK installer is built from the external `frostyard/bootc-installer` repo (`packages.yml:1825`) |
| Observability | scanned — nothing substantiable | The full image keeps default journald. The minimal image sets `Storage=none` on purpose (`src/minimalpostinstall/etc/systemd/journald.conf.d/00-minimal.conf:2`, `Containerfile.minimal:26`). Boot scripts log to the journal via systemd units; error trackers, metrics and health endpoints do not apply to an OS image (`HEALTHCHECK NONE`, `Containerfile:202`) |
| Compliance | findings | hardcoded Cloudflare/Google DNS (`ifupdown2-autoconf:30`, `:50`). License is LGPL-2.1 (`LICENSE:1`, `Containerfile:13`); a per-package license audit of the built debs was not run (no `cargo deny` / license-checker config in the repo) |
| Performance | findings | Not declared perf-sensitive in `README.md`, but the minimal image targets low idle RAM (`Containerfile.minimal:5-6`). Only finding: Recommends pulled into the full image (`Containerfile:101`) |
| Documentation drift | findings | `config.yml:4` vs `config.yml:11`; `Containerfile.minimal:11-19` vs `:107`; `Containerfile:170`. The docs written this audit were cross-checked: the `docs/testing-quality.md` claim of 35 tests matches `workflows/tests.yml`, and the cited paths resolve |

## Coverage gaps

- The shared pipeline `DaemonCores/DaemonCores-CI` (job graph, quality gate, privileged ISO jobs, secret handling) is outside this repo and was not audited.
- Whether ISC dhclient escapes `|`, `&` or `;` in the `domain-name` it writes to the lease file decides how severe [TD-20261018-dhcp-domain-unsanitized-sed](tech-debt/TD-20261018-dhcp-domain-unsanitized-sed) is. This was not tested.
- No Medium findings were trimmed; total is 13 (4 Medium, 9 Low).

## Reconciliation candidates

None. `docs/tech-debt/` did not exist before this audit, so there are no previous TDs.

### Code-quality audit (2026-10-18)


Focused code-quality audit, 2026-10-18. Scope: shell scripts (`workflows/bootc-debs-builder/**/usr/*bin/*`, `bootc-finalize`), inline `build:` scripts in `workflows/bootc-debs-builder/packages.yml`, the three Containerfiles, and `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py`. The repo has no templates, CSS or web assets. Findings that match existing TDs reuse their IDs, with an `audit_history` entry appended.

| ID | Problem | Area | Severity | Audit status |
|---|---|---|---|---|
| [TD-20261018-kernel-modules-bootstrap-duplication](tech-debt/TD-20261018-kernel-modules-bootstrap-duplication) | Kernel-source bootstrap that was copy-pasted in 3 linux-modules-* builds, now shared in `lib/kernel-prepare.sh` | Backend | Medium | Confirmed by user |
| [TD-20261018-swallowed-errors-ostree-migration](tech-debt/TD-20261018-swallowed-errors-ostree-migration) | `&& cp … \|\| true &&` swallows mkdir failures (`Containerfile:179`, `Containerfile.minimal:267`) | Infra | Low | Confirmed by user |
| [TD-20261018-grub-efi-entries-duplicated-pins](tech-debt/TD-20261018-grub-efi-entries-duplicated-pins) | GRUB version/branch/commit pins and build steps duplicated in amd64/arm64 entries (`packages.yml:1150-1006`, `:1149-1151`) | Backend | Low | Confirmed by user |
| [TD-20261018-grub-efi-arm64-unconsumed](tech-debt/TD-20261018-grub-efi-arm64-unconsumed) | grub-efi-arm64-signed built and signed, but nothing in the repo installs it (Inferred) (`packages.yml:1338`) | Backend | Low | Confirmed by user |
| [TD-20261018-firstboot-duplicated-prompt-logic](tech-debt/TD-20261018-firstboot-duplicated-prompt-logic) | Password loop duplicated, and the display-name pipeline duplicated and diverged (`firstboot-user-setup:59-67` vs `:149-150`) | Backend | Low | Confirmed by user |
| [TD-20261018-domain-set-dead-reset-branch](tech-debt/TD-20261018-domain-set-dead-reset-branch) | Unreachable, buggy `resetdomaine` branch (`domain-set:44-58`) | Backend | Low | Confirmed by user |
| [TD-20261018-orphan-polkit-rule-copy](tech-debt/TD-20261018-orphan-polkit-rule-copy) | Byte-identical dead polkit rule under `/etc/rules.d/` | Other | Low | Confirmed by user |

## Checklist results

- **Templates / markup**: N/A. The repo has no HTML or templating engine. `hosts.tpl` and `issue.tpl` are `sed` placeholder files.
- **Styles**: N/A. The repo has no CSS or SCSS.
- **God files**: verified clean for imperative code. The largest scripts are `firstboot-user-setup` (267 lines), `bootc-finalize` (105) and `gen-recipe.py` (67). `packages.yml` (1713 lines) is a per-package declarative manifest. Its size is a symptom of the duplicated build bodies above, not of mixed responsibilities.
- **Dead code**: `resetdomaine` (existing TD), the orphan polkit rule (existing TD) and `grub-efi-arm64-signed` (Inferred, new TD).
- **Swallowed errors**: `|| true` in the ostree migration (existing TD) and on the kernel purge chain (folded into the kernel bootstrap TD). Other `|| true` uses were sampled and are deliberate and commented, for example `firstboot-user-setup:124-130` and `ifupdown2-autoconf:13`, `:52`.
- **Copy-paste logic**: three findings above (kernel bootstrap, GRUB entries, firstboot prompts), plus the existing Containerfile phase duplication.
- **Typing hygiene**: `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` has one function with a `-> None` return annotation and a bare `list` annotation at `:34`. This is negligible for a 67-line script and verified clean. The shell scripts use `set -euo pipefail` and Google-style function headers.
- **TODO/FIXME/HACK**: 0 in source (grep over Containerfiles, `workflows/`, `scripts/`, `src/`, `kernel/`, `kernel/modules/` and `.github/`). Verified clean.
- **Assets**: the 4 SVGs in `assets/installer/` are vector files. No raster images over 300 KB. Verified clean.
- **Requests in loops / memoization**: N/A. The repo has no request path. The only loops are `for grp …` with `getent`/`usermod` in `firstboot-user-setup:249-253`, which run once at first boot.

### Docker / container audit (2026-10-18)


Scope: `Containerfile`, `Containerfile.minimal`, `Containerfile.iso`, `.dockerignore`, `.github/workflows/pipeline.yml`. No `docker-compose*.yml` / `compose*.yaml` in the repo, so section B (compose) is not applicable.

The images are bootc/ostree **bootable OS images** (`LABEL containers.bootc=1` [src: file: Containerfile.base:17]), not long-running app containers. Therefore:
- No `USER <non-root>`: N/A. The image is a root filesystem booted by systemd as PID 1 (`STOPSIGNAL SIGRTMIN+3` [src: file: Containerfile.base:11]).
- `HEALTHCHECK NONE` is set explicitly with a rationale in all three files [src: file: Containerfile:211] [src: commit: cd65120] [src: file: Containerfile.iso:117].
- Multi-stage and `COPY --chown`: N/A. There is no build toolchain stage, and every `COPY` writes OS files that root must own.
- Apt list cleanup is global via `DPkg::Post-Invoke` [src: file: src/debianpreinstall/etc/apt/apt.conf.d/99-apt-clean:1].
- No secrets in `ARG`. The only remote fetch (bootc GPG key) is checked with `sha256sum -c` [src: file: Containerfile.base:61-66]. No `ADD <url>`.
- Image tag derivation and push live in the external shared workflow [src: file: .github/workflows/pipeline.yml:71] <!-- TODO: verify — DaemonCores-CI is outside this repo -->.

| ID | Problem | Area | Severity | Audit status |
|---|---|---|---|---|
| [TD-20261018-image-vuln-scan-not-evidenced](tech-debt/TD-20261018-image-vuln-scan-not-evidenced) | No trivy/grype/snyk scan is visible for the published images. The build runs in the external DaemonCores-CI workflow (`.github/workflows/pipeline.yml:71`). Remediation: confirm the shared workflow has a scan, or add one after the image build. | CI | Medium | Confirmed by user |
| [TD-20261018-unpinned-base-images](tech-debt/TD-20261018-unpinned-base-images) | `FROM debian:trixie` and `FROM ...:latest_${ARCH}` use no digest (`Containerfile:5`, `Containerfile.minimal:68`, `Containerfile.iso:28`), so builds are not reproducible. Remediation: pin the digest and let Dependabot bump it, or record this as an accepted decision. | Infra | Low | Accepted decision |
| [TD-20261018-full-image-install-recommends](tech-debt/TD-20261018-full-image-install-recommends) | Phase 3 `apt install -y` has no `--no-install-recommends` (`Containerfile:101`), which pulls unreviewed packages into the image. Remediation: add the flag and list the wanted recommends explicitly. | Infra | Low | Confirmed by user |
| [TD-20261018-dockerignore-incomplete](tech-debt/TD-20261018-dockerignore-incomplete) | `.dockerignore` has no `.env*` glob and sends `.kronn/`, `.claude/`, `.mcp.json` and `docs/` into the build context (`.dockerignore:1-10`). Remediation: switch to an allow-list. | Infra | Low | Confirmed by user |
| [TD-20261018-iso-cache-order-recipe-before-apt](tech-debt/TD-20261018-iso-cache-order-recipe-before-apt) | `COPY Containerfile*` and the recipe generator run before the apt layer (`Containerfile.iso:59-86`), so any variant edit invalidates the apt cache. Remediation: move the apt install above the recipe-gen steps. | Infra | Low | Confirmed by user |

### Security audit (2026-10-18)


Focused security audit (0.8.2), 2026-10-18. Scope: OS image build (Containerfiles, overlays, first-boot scripts) and CI callers. There is no web application, HTTP server, database or auth backend in this repo, so the web-specific checklist items are N/A.

| ID | Problem | Area | Severity | Audit status |
|---|---|---|---|---|
| [TD-20261018-ssh-host-keys-baked-in-image](tech-debt/TD-20261018-ssh-host-keys-baked-in-image) | openssh-server is installed at build time and nothing removes or regenerates host keys, so all deployments may share a public host key (`Containerfile:136`, `Containerfile.minimal:189`) | Security | High | Confirmed by user |
| [TD-20261018-no-image-signature-policy](tech-debt/TD-20261018-no-image-signature-policy) | cosign-signed images, but no host-side `policy.json`/sigstore requirement while the auto-update timer is enabled (`workflows/bootc-debs-builder/preinstall/output/bootc/DEBIAN/postinst:6`) | Security | Medium | Confirmed by user |
| [TD-20261018-reusable-workflow-main-ref](tech-debt/TD-20261018-reusable-workflow-main-ref) | Shared workflows called at `@main` with `secrets: inherit` + write/id-token permissions (`.github/workflows/pipeline.yml:57-71`) | CI | Medium | Confirmed by user |
| [TD-20261018-unverified-build-downloads](tech-debt/TD-20261018-unverified-build-downloads) | yq/gh/rustup/ostree fetched without checksum or version pin (`workflows/env.yml:99-102`, `workflows/bootc-debs-builder/packages.yml:1343-1175`) | Security | Medium | Confirmed by user |
| [TD-20261018-dhcp-domain-unsanitized-sed](tech-debt/TD-20261018-dhcp-domain-unsanitized-sed) | DHCP domain interpolated unescaped into a root sed program on `/etc/hosts` (`workflows/bootc-debs-builder/ifupdown2/usr/sbin/domain-set:32-36`) | Security | Medium | Confirmed by user |

## Checklist results

**Secrets & credentials**
- Tracked `.env*` files: verified absent (`git ls-files -- '*.env*' '.env*'` returns nothing).
- Secret value scan: Not evaluated safely (requires Kronn's local secret scanner).
- CI YAML credential hygiene: Not evaluated safely (requires Kronn's local secret scanner). Structural fact: `.github/workflows/pipeline.yml` and `.github/workflows/docs-wiki-sync.yml` use `secrets:` (both `secrets: inherit`). No docker-compose files exist.
- Private keys/certs (`*.pem`, `*.key`, `*.p12`, `id_rsa*`, `*.pub`, `.ssh/`): verified absent from tracked files.
- `git log --all -S 'BEGIN PRIVATE KEY'`: verified absent, no commits.

**Authentication & sessions**
- Session cookies: N/A, no HTTP service in this project.
- Password storage: passwords are set through `chpasswd` (`firstboot-user-setup:241,244`), which uses the system PAM/`ENCRYPT_METHOD` hash (Debian default yescrypt, hypothesis). There is no custom hashing.
- JWT secret sourcing / hardcoded Bearer: Not evaluated safely (requires Kronn's local secret scanner). No JWT library in the repo.
- Password reset tokens: N/A.
- Live ISO: the `live` user has an empty password (`Containerfile.iso:101`), autologs in on tty1 and gets polkit `YES` only for `org.tunaos.Installer` (`src/buildisopreinstall/etc/polkit-1/rules.d/50-bootc-installer-live.rules:2-4`). This is by design for installer media; the user is not in `sudo`. Not a finding.
- First boot: root SSH password login is opt-in (`firstboot-user-setup:256-262`). Verified present.

**Input validation & injection**
- SQL: N/A, no database.
- Shell: no `eval`/`sh -c` on external input in shipped scripts. The only external-input-into-root-command path is the DHCP domain → sed (TD-20261018-dhcp-domain-unsanitized-sed). The first-boot username is regex-validated (`firstboot-user-setup:160`).
- File paths: `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` reads only build-context paths passed by `Containerfile.iso:63-67`. Not user-controlled.
- Templates (XSS): N/A, no HTML templates.
- Deserialization: `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py` uses `json.load` only. Verified: no pickle/yaml.load.

**Transport & headers**
- HTTPS / HSTS / CSP / X-Frame-Options / nosniff / CORS: N/A, no HTTP server.
- APT transport: Debian sources are rewritten to `https://` at build (`Containerfile:64`) and signed with `Signed-By` keyrings. The project repo key is SHA-256 pinned (`Containerfile.minimal:151-154`). Verified present.

**Dependencies & supply chain**
- Lockfile: N/A for this repo. Rust crates are built from upstream release tarballs, whose lockfiles live outside the repo.
- Dependabot: verified present for `github-actions` and `docker` (`.github/dependabot.yml`). No cargo/deb audit step is wired for the from-source bootc/bootupd/ostree builds (Inferred, see TD-20261018-bootc-stack-behind-upstream in the main TD index).
- Unpinned downloads / git refs: see TD-20261018-unverified-build-downloads and TD-20261018-reusable-workflow-main-ref.

**SSH/CI deploy**
- `StrictHostKeyChecking=no`: verified absent.
- Deploy SSH key rotation: N/A, no SSH-based deploy (publishing goes to GHCR/Pages through the shared workflow).
- `pull_request_target`: verified absent from `.github/workflows/`.

### Not-applicable domains

Not applicable: this repo builds Debian bootc OS images (Containerfiles, shell scripts, config files) and ships no HTML/CSS/JS or GUI code — the only UI-adjacent files are branding SVGs in `assets/installer/` consumed by the external GTK bootc-installer, whose widgets live outside this repo.
Not applicable: this repository builds Debian bootc OS container images (Containerfile, Containerfile.minimal, Containerfile.iso, kernel configs, systemd/apt drop-ins) and exposes no HTTP/REST/GraphQL API — the only code is a CLI helper, `src/buildisopreinstall/usr/libexec/debian-bootc/gen-recipe.py`.
Not applicable: debian-bootc is a bootable OS container image build (Containerfiles, rootfs overlays, shell/Python build scripts) with no database, schema, migrations or ORM layer in the repository.
Not applicable: this repo builds bootable Debian OS container images (Containerfiles, shell scripts, systemd units) and has no database, HTTP service, frontend or request-serving backend to profile; build-cache and image-size concerns are already tracked by the Docker audit (TD-20261018-iso-cache-order-recipe-before-apt, TD-20261018-full-image-install-recommends).

## 2026-11-20 — Kernel performance and GPU: work to resume later (TODO, NOT DONE)

Owner decision (P-797): no performance or GPU claim is published until the result meets expectations; GPU measurements are dropped for now.

- **Kernel perf.** A/B on the Proxmox server (`7.2.15-ia` vs the stock kernel) measured the whole stack (kernel 7.2 vs 7.0, config, patches), not one patch; the two passes did not run at identical load. Stock was better on hackbench (~18-19%) and fio shm (~6%); `ia` better on pipe (~7%); cyclictest and randmem equal within noise. To do: isolate each patch/config option, identical load, repeated runs, before any claim.
- **GPU.** Not measured. Hardware available on the server: GTX 1660 (TU116), RTX 2080 Ti (TU102), AMD Cezanne iGPU. To do: define comparable tests (compute and driver stack) per kernel profile.
- Until then the presentation message states the kernels and GPU drivers as features, with no figure.

# Debug note (image-test local replay)

## 2026-11-20 local replay of the CI boot test (image-test.sh) on the published :latest image
- Symptom: `sudo bash ci-boot.sh` (root pull + image-test.sh prepare/test) fails in install-fs.sh with `E: Sub-process /usr/bin/dpkg returned an error code (1)`, before any boot.
- Proven cause (docker run of the image, same apt): `command -v bootupd` is empty (the daemon is /usr/libexec/bootupd; the CLI is /usr/bin/bootupctl; the image ships bootupd 0.3.2), so install-fs.sh ran `apt-get install bootupd`. The published APT repo (Release 2026-11-15) offers bootupd 0.4.0, whose postinst fails with `error: grub is not present in metadata`.
- Fix: test on `bootupctl` in install-fs.sh. Validated live: the replay now reaches `Installation complete!`, and the installed disk boots under QEMU/OVMF Secure Boot (kernel 7.2.15-x64v1-xanmod1, `systemctl is-system-running` = running, SSH reachable).
- Separate bug to handle: the bootupd 0.4.0 deb postinst (grub metadata absent).

## 2026-11-20 CI: both image jobs fail at `apt install bootupd` (run 44664143967)
- Symptom: Full Pipeline run 44664143967 (push 19b07e8), jobs "Build images (amd64/arm64)": `image latest: build-failed`, `latest-4k` build-failed, children blocked. Log: `Setting up bootupd (0.4.0)` -> `Generated update layout for EFI: shim ...` -> `error: grub is not present in metadata` -> dpkg exit 1.
- Proven chain: (1) the published APT repo lists only `bootupd 0.4.0` and `debian-bootc-keyring` in `dists/trixie/main/binary-{amd64,arm64}/Packages`; (2) so the image installs Debian's stock `grub-efi-arm64-signed 1+2.12+9+deb13u2` (log line "Unpacking grub-efi-arm64-signed"), not our staged one that places grub under `/usr/lib/efi/grub2/...`; (3) the bootupd postinst (`preinstall/output/bootupd/DEBIAN/postinst`) runs `generate-update-metadata` and finds shim only.
- Why the repo is empty: before 14/11 a successful scoped run (`only_deb`) published its own debs alone and erased the pool (comment in bootc-debs-builder.yml, `carry_over: true`). The 15/11 run (43760368827, only bootupd) then had nothing left to carry. `carry_over` is already fixed; the lost packages are not restored by it.
- Fix path: one unfiltered debs run (workflow_dispatch run_debs=true, run_image=false, run_iso=false) to repopulate the repo, then images and ISO.
- Blocker for the autonomous session: `gh workflow run` was denied by the auto-mode classifier. Needs the owner to dispatch it (or to allow it).
