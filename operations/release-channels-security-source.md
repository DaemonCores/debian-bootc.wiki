---
name: release-channels-security-source
description: English rendering of the owner's design conversation (P-790) for the stable/security channels, automatic pinning, care delay and client update policy
metadata:
  type: reference
---

# Release channels and security updates: source conversation

Source: design conversation the owner pasted in prompt P-790 (2026-11-20, French; the verbatim text stays in the private prompt ledger because git artifacts are English only). This page is a complete rendering of its decisions and advice, kept as the single reference the implementation follows. Do not redesign it; apply it. Summary of the owner's decisions: [Handoff-Decisions](../Handoff-Decisions) sections "Release channels stable / security" and "Git flow channels".

## Origin of the idea
The owner planned a slow rolling release (about 1 month) with a `stable` channel under manual validation, and asks for a `security` channel, linked to a reliable vulnerability source and correlated with the integrated APT repositories, that automatically rebuilds the OCI image with security patches on top of `stable` once a day.

## Security channel pipeline (daily, conditional)
Sources: Debian Security Tracker JSON (`https://security-tracker.debian.org/tracker/data/json`), DSA/DLA announcements, or simply the `<suite>-security` repository on `deb.debian.org/debian-security` (a version change there means a fix).
1. Detection: in a container based on the `stable` image run `apt-get update` then `apt-get -s upgrade` (or `apt list --upgradable`) restricted to the security repository. Empty list: no rebuild, early exit.
2. CVE correlation: scan the stable image with Trivy or Grype (Debian Security Tracker data, `--ignore-unfixed`) for the changelog and a severity threshold (for example immediate rebuild if CVSS >= 7, otherwise batch).
3. Build: `FROM stable@sha256:...` (digest pin) + `apt-get install --only-upgrade` of the affected packages only, or `apt-get upgrade` with sources limited to `-security`. For bootc this is a plain layered `Containerfile`.
4. Tests: boot smoke test in a VM (bootc-image-builder / QEMU), critical services OK, before promotion.
5. Publication: tags `security` and `security-YYYYMMDD`, cosign signature, SBOM (Syft) attached.
Points of attention:
- security drifts away from stable every day: the next monthly stable promotion starts from scratch and absorbs the patches, otherwise layers pile up.
- Always rebuild from `stable`, never from yesterday's `security`: no accumulation, each build reproducible (stable + current state of the security repository).
- Sensitive packages (kernel, systemd, glibc, openssl) need a reboot: decide whether the security channel is auto-applied on machines or only offered.
- Reproducibility: snapshot.debian.org can freeze the repository state at a date to trace exactly what was installed.
- False positives: the tracker marks some CVEs "no-dsa" or "postponed"; never trigger a rebuild on those, only on a real version change in `-security`.
- Implementation: a scheduled CI workflow (cron) whose detection step exits early when nothing changed.

## Kernel live patching
Possible (kpatch / `CONFIG_LIVEPATCH`) but Debian has no official service; patches must be produced per CVE with kpatch-build; only function changes are patchable; it is a reprieve, not a replacement; the module loaded outside the image creates drift against the bootc model. Safer first: systemd soft-reboot (userspace only) and kexec, coordinated reboots (rebootd, Kured) with maintenance windows. Live patching is deferred, only for "critical + zero downtime + single machine".

## Client update policy: mechanism, not policy
Enterprise practice (orders of magnitude): critical or actively exploited CVE (CISA KEV) fix within 24-72 h; high about 7 days; medium about 30 days. Those who tolerate no downtime rely on redundancy (HA, node-by-node rolling reboot, traffic drain), not on single-machine reboot.
- Use systemd timers, building on `bootc-fetch-apply-updates.timer`.
- Drop-in config (for example `/etc/daemoncores/updates.conf`) with modes: `off` (nothing automatic); `notify` (DEFAULT: `bootc upgrade` stages the image, notifies, no reboot); `auto-stage` (download and prepare, apply at next reboot); `auto-apply` (apply and reboot inside a defined window).
- Parameters: channel (`stable` / `security`), maintenance window, severity threshold to leave the window (critical = immediate), random jitter so a fleet does not reboot at once.
- Pre/post hooks (`/etc/daemoncores/hooks.d/`) for drain, health checks, reboot coordinator.
- Fleet coordination is documented, not reimplemented: Kured (Kubernetes), FleetLock/etcd locks (like Zincati on Fedora CoreOS), Ansible.
- Automatic rollback: if the health check fails after reboot, `bootc rollback`.
- Where: bootc-installer (initial choice of mode and channel, no aggressive default); ujust (change mode, `ujust updates-status`, enable the timer); the config must also be injectable through the image or a config-management tool.
- bootc does NOT download in the background by default: a timer must be enabled; with default `notify` there must be at least an automatic stage and a visible alert, otherwise machines stay unpatched unnoticed.

## What the project may and may not promise
- Community project, solo maintainer, no paid contractual support: best effort. Docs must not promise more than is delivered.
- The "24 h" depends on Debian: delay = Debian security delay + at most 24 h; do not promise coverage of `unfixed` or `no-dsa` CVEs.
- Monitor the CI: alert if no `security` build succeeded for N hours (a silently broken pipeline voids the promise).
- Transparency: per-build changelog (updated packages, fixed CVEs), SBOM, cosign signatures, "reboot required" indicator (kernel, glibc, systemd).
- Own components (bootc fork, installer, ujust, scripts) are the maintainer's responsibility.
- Reliable rollback, otherwise a patch that breaks production makes people reluctant to apply fast.
- Publish a small `SECURITY.md`: channels, target delays, how to report a flaw. Docs to fix: "monthly automated security rebuilds" must become the daily conditional rebuild; the 30-day fix promise must be best effort.

## Scope and kernels
Advice given: present first a stock base to bootc/ublue (stock Debian kernel amd64 + arm64), keep the optimised kernel/GPU variants as opt-in, labelled experimental / best effort, outside the guaranteed security channel, support matrix in `SECURITY.md` (stock = guaranteed, variants = best effort). The owner replied: kernel and modules are signed end to end, MOK enrolment is automated, the 14 kernels are being debugged, patches come from URLs of third-party projects (Proxmox, Xanmod, CachyOS) with latest-mainline detection so the kernel bumps automatically; no local patch. Remaining human maintenance: build errors from breaking changes; cascading patch removal was rejected because it would ship a kernel different from the announced one without saying so. For these kernels "security" means "latest mainline with the shipped patches", not a Debian-patched kernel: state it in the docs and keep manual validation on `stable`.

## Automatic pinning, care delay and advisory gate (kernel patch sources; reused for channels)
Owner position: no manual pinning of commits, because the owner cannot judge a diff and a manual gate would only slow the legitimate 99%; prefer a CI that reacts fast and autonomously; drift is already detected and reported by an automatic issue.
Accepted answer: pinning is not reviewing, and it can be automatic:
1. Automatic pin: CI resolves "latest" to the exact commit on every build, writes it in the SBOM and the changelog, and the build follows that exact commit. Gives traceability (which builds are affected if a source is compromised), reproducibility (rebuild yesterday's kernel identically), and automatic signature verification when a source signs its tags or releases.
2. Care delay of 24-48 h on the age of the commit before adopting it: it lets the community spot a problem; independent of any feed.
3. Advisory gate: before adopting a commit, CI checks for open advisories on the source or project (GHSA, OSV); if there is one, it stops and opens an issue.
4. Critical-CVE bypass: if a feed (CISA KEV, linux-cve-announce) announces a serious flaw that the next bump fixes, CI skips the care delay.
Feeds: OSV.dev (API), GitHub Security Advisories, linux-cve-announce (kernel.org is a CNA), CISA KEV, CERT-FR (ANSSI) mainly for human alerting (CNIL is not a vulnerability source). These feeds detect known CVEs, not the compromise of a patch repository: that is what the care delay is for.
Residual risk of "everything automatic, nothing reviewed" is assumed and must be stated in `SECURITY.md`: the kernel follows third-party sources without human review; SBOM and provenance logs must exist from the start so that a competent contributor can audit.
Defensive measures on build failure (kernel lane): a failed build publishes nothing and the variant keeps its last valid kernel; each variant fails independently; an alert fires and the age of the last good build is displayed ("variant X: kernel frozen for N days").
