# Handoff — configuration

- **Manifest** (`packages.yml`): overlay-tree class entry with
 `variant-env: PKG`, `variant-source: "{variant}"`,
 `deb-glob: "{variant}_*"`; variant entries carry env only (PKG,
 VER_SUFFIX); version suffixes `+bootc8` (ifupdown2) and `+bootc1`
 (systemd-timesyncd); EXTRA_EXEC hooks listed; 19 expanded entries.
- **Workflows**: thin callers to DaemonCores-CI reusable stages (bootc
 build, debs, image tests, ISO); unsigned-kernel twin-suffix matrix
 covered by a dedicated test.
- **Lint configs tracked**: `.yamllint.yml`, `.hadolint.yaml`,
 `.shellcheckrc`, `.editorconfig`.
- **Hooks**: `core.hookspath=.githooks` (pre-commit docs gate +
 doc-sync pair); `.git/hooks/commit-msg` refuses attribution lines;
 global `~/.config/git/hooks` delegators run both layers.
- **Signing**: cosign signature policy in the image
 (`/etc/containers/policy.json`), public pin
 `/etc/pki/containers/image-signing.pub`; key regeneration is a
 contractual event documented in the README notice.
- **Tests**: boot/reboot SSH timeouts 60s each; unsigned-kernel test
 checks the exact twin_suffix matrix emitted by the variant
 discovery.