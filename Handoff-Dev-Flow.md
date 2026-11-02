# Handoff — dev flow

## Repository shape

- Hooks: the repository sets `core.hookspath=.githooks`; `.githooks/`
 carries the `pre-commit` docs gate, now joined by the doc-sync pair:
 `post-commit` (marks `docs-sync-pending` when source paths changed
 without docs/wiki) and `pre-push` (refuses a main push with the
 marker, a dirty wiki, or a commit fresher than the last dated wiki
 `Handoff-Changes.md` entry). The global `core.hooksPath` delegators
 run `.githooks` hooks through `core.hookspath`.
- Wiki: sibling clone `../debian-bootc.wiki` exposed by the
 `docs/debian-bootc.wiki` symlink; the wiki clone has its own
 commit-on-main pre-commit and a `merge=union` `.gitattributes`.
- The reference docs set under `docs/` (Home, architecture, decisions,
 gotchas, operations, reference, tech-debt...) stays tracked and
 cited; the wiki carries the handoff.

## Commit rules

- Zero AI attribution in any commit (a commit-msg hook in `.git/hooks`
 also refuses attribution lines; global guards apply on top).
- British spelling; English documentation.
- Every commit that moves a public surface moves the docs in the same
 commit — the pre-commit docs gate fails otherwise.
- Manifests keep the house shape: block scalars, 2-space indents,
 variant dedup; doc line citations re-checked in the same commit.

## Validation gates

- pytest (57 tests passing on the current state), yamllint, hadolint,
 shellcheck configs are tracked (`.yamllint.yml`, `.hadolint.yaml`,
 `.shellcheckrc`).
- `bash -n` and a YAML parse on any workflow/manifest touched.
- Version bumps of repacked packages go with a CDN-cache escape bump
 (+bootcN) and the corresponding lock regeneration.