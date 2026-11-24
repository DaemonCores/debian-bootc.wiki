# Security channel: implementation status

Implementation of [release-channels-security-source.md](release-channels-security-source.md). Source of truth: the files named below.

## Pipeline

Reusable workflow `DaemonCores-CI/.github/workflows/security-channel.yml`, called daily (cron `17 4 * * *`) by `debian-bootc/.github/workflows/security.yml`.

| Job | What it does | Script |
|-----|--------------|--------|
| detect | Pins `stable` by digest, runs `apt-get -s upgrade` in it, keeps only `-security` upgrades. Empty list: stop. | `scripts/security-detect.sh` |
| rebuild | `FROM stable@digest`, `apt-get install --only-upgrade` of the listed packages, per arch (amd64, arm64), pushed as `security-candidate_<arch>`. | `scripts/security-containerfile.sh` |
| smoke | Boots each candidate (amd64, arm64) on a native runner. | `image-test/image-test.sh` |
| promote | Tags `security` and `security-YYYYMMDD`, signs with cosign, publishes a prerelease `security-YYYYMMDD` with the changelog and the amd64 package list. | `scripts/security-changelog.sh` |

The rebuild always starts from stable, never from the previous security image.

## Known gaps

- The workflow has not run end to end: no `stable` tag exists until the first main run passes the alias step.
- Detection and the package list are amd64 only. The arm64 candidate is built and boot-smoked on a native runner, but that job has never run.
- The package list is a `dpkg-query` dump, not an SPDX SBOM.
- Care delay, advisory gate, critical-CVE bypass and automatic pin are not applied to Debian `-security` packages yet.
