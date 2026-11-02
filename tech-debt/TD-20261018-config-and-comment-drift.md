---
name: td-20261018-config-and-comment-drift
description: config.yml comments contradict the values they describe.
metadata:
  type: tech-debt
  audit_history:
    - date: 2026-10-18
      status: Verified in source
      reviewer: Full audit
      note: first detection
    - date: 2026-10-18
      status: Confirmed by user
      reviewer: Kronn audit validation card
      note: "Confirmed through an audit validation card."
---

# TD-20261018-config-and-comment-drift

- **Area**: Docs
- **Severity**: Low
- **Status**: Fixed
- **Effort**: S
- **Blast radius**: local (1-2 files)

## Problem (fact)
`config.yml` says `nosign` is the default and `both` is '(future)', but sets `default: both`.

## Impact
A maintainer reading config.yml expects unsigned modules while CI builds both.

## Where (pointers)
- `config.yml:4` — comment: nosign is default
- `config.yml:6` — comment: both is future
- `config.yml:11` — actual `default: both`

## Suggested direction
Align the config.yml comment with the chosen default, or the value with the comment.

## Resolution (commit c083560)
- `config.yml`: comment updated — `nosign` is no longer labelled "default", `both` is now labelled "default".
