# spdid 0.1.1 — GitHub staging and release protocol

The canonical package repository is https://github.com/a-chagas/spdid, public
`main` at frozen `spdid` 0.1.0 commit
`1bbd18066f806ede61531c36ba06a833a214e388` (verified 2026-12-11).
The current 0.1.1 source is private and validated; this staging tree is NOT
published, and no 0.1.1 branch or tag was pushed during G7.02.

## Authoritative inputs

- G6.02 private release candidate tarball SHA-256:
  `9d51a157522cff6aa2f1f848f147a3b52129a9862a3df6a9d62503985539144d`.
- G6.02 source ZIP SHA-256:
  `01378797932fdf0dd2cb5c7bf5ed4c8835b6958384b8748ac373ea23fad79ea2`.
- G6.03 R-hub v2: Atlas R-devel, Linux R-devel, macOS ARM64 R-devel and
  Ubuntu R-release: four `R CMD check` results `Status: OK`; 576 PASS,
  0 FAIL, 0 WARN, 2 SKIP (unavailable external ULEZ inputs) per platform.
  https://github.com/r-hub2/honest-swallow-spdid/actions/runs/48818911945

## Local staging procedure (not an authorization to publish)

1. Obtain a clean, authentic checkout of `a-chagas/spdid` at the exact base
   commit above. `git status --porcelain` must be empty.
2. Extract the accompanying G7.02 staging ZIP and run
   `G7_02_APLICAR_STAGE_LOCAL.ps1 -RepoDir <checkout>` in PowerShell.
   The script checks the base SHA, creates a LOCAL branch
   `release/v0.1.1-g7-staging`, copies the prepared source tree, and prints
   changes. It never creates a commit or pushes to GitHub.
3. Review `git diff`, the G7.02 SHA manifest and the source-only package.
   Do not delete the Git history, `.git` or the baseline commit.
4. Before public GitHub actions, approve the Git diff, run source tests,
   build and check from the checkout, record a new `R CMD build` tarball hash,
   and reconcile it with the G6.02 validated release candidate.
5. A new tarball is a NEW artifact even if unchanged algorithms are confirmed.
   Follow the frozen R-hub v2 contract and obtain fresh explicit approval
   before uploading any changed release candidate to R-hub or CRAN.
6. GitHub push, tag, release and CRAN submission require separate approvals.
   `spdid` 0.1.0 was submitted to CRAN 2026-12-08 and last authoritative
   notice reported manual review pending; do not assume a result.

The 0.1.0 baseline, R-hub v2 contract and JSS manuscript remain frozen.
The existing GitHub Actions job is retained from `main` as a supplementary
`--no-manual` check, not a replacement for full Windows `--as-cran` and the
four-platform R-hub homologation. No external ULEZ/LAQN data are bundled.

**Important:** README.md and NEWS.md are preserved byte-for-byte from G6.02,
including historically worded pending-validation messages. The updated
homologation is in `docs/G7_02_...`; editorial synchronization of README/NEWS
is a separate successor requiring updated integrity manifests and validation.

## G7.02 staging v02 integrity correction

This staging tracks `inst/doc/spdid-static-workflow.Rmd` (identical to the
canonical vignette source) because frozen G4/G6 integrity tests require
its original G6.02 bytes during `testthat::test_local()`. Generated
`inst/doc/*.R`, `inst/doc/*.html` and `build/vignette.rds` remain excluded
from Git. The source candidate and all R algorithm/test files are unchanged.
