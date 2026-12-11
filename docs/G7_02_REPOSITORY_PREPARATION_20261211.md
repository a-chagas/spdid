# SPDiD 0.1.1 — G7.02 | source staging for repository distribution

**Date:** 2026-12-11. **Mode:** audit / preparation only; **not a GitHub
publication, not a CRAN submission, not a JSS manuscript update.**

## Baselines and verified evidence

- Official GitHub: `a-chagas/spdid`, `main` at
  `1bbd18066f806ede61531c36ba06a833a214e388` (`Version: 0.1.0`).
  GitHub connector comparison: `main` IDENTICAL to base; no 0.1.1 branch.
- Frozen baseline 0.1.0 tarball SHA-256
  `5ac7d3edb13b498d7387e90137acdd369e79b7f682c08ee67453642782b1f40e`.
- G6.02 source ZIP SHA-256
  `01378797932fdf0dd2cb5c7bf5ed4c8835b6958384b8748ac373ea23fad79ea2`.
- Homologated G6.02 release candidate SHA-256
  `9d51a157522cff6aa2f1f848f147a3b52129a9862a3df6a9d62503985539144d`.
- Four-platform R-hub G6.03 homologated: `Status: OK` in all four;
  576 PASS, 0 FAIL, 0 WARN, 2 SKIP per platform. The ULEZ skips are
  unavailable external empirical inputs, NOT empirical PASS.

## Staging design (source-only, no rebuilding)

Package files from the authentic G6.02 *source ZIP* are preserved byte for
byte. Three generated files are deliberately NOT tracked in the repository:
`build/vignette.rds`, `inst/doc/spdid-static-workflow.{R,html}`.
The `inst/doc/spdid-static-workflow.Rmd` source mirror is intentionally
tracked byte-for-byte because frozen G4/G6 integrity tests assert its
presence and exact checksum. The mirror is identical to the canonical
`vignettes/spdid-static-workflow.Rmd`. This prevents a false source
`testthat::test_local()` regression in clean Git checkouts. The validated
final tarball and G6.02 ZIP remain intact in the Google Drive project.

The staged repository adds/preserves the Git-only files `.Rbuildignore`,
`.gitignore`, `.github/workflows/R-CMD-check.yaml`, `LICENSE`,
`GITHUB_SETUP.md`, `cran-comments.md`, plus this `docs/` dossier.
`.github` and `docs` are excluded from `R CMD build`; no external ULEZ/LAQN
raw/processed dataset is included. The `inst/validation/ulez_inputs.csv`
file is a short *inventory of input filenames*, not ULEZ data.

### Configuration correction

On GitHub 0.1.0, `.Rbuildignore` contained `^README\.md$`. This is
incompatible with the G6.02 distribution tarball, which DOES contain
`README.md`. The staging removes the exclusion. `.gitignore` adds
`build/` and generated `inst/doc` outputs while excepting the
source `.Rmd` mirror that frozen integrity tests require. These are
Git-only modifications: every original package file is unchanged.

The GitHub Actions workflow is retained byte-identical to the 0.1.0 tree.
Its `--no-manual` CI check is supplemental; it is not evidence that the
new source checkout reproduces the original G6.02 tarball or the multi-
platform R-hub check. Do not silently substitute this CI for the frozen
R-hub v2 protocol.

### Documentation freeze / future editorial gate

`README.md` and `NEWS.md` are byte-identical to the G6.02 approved source;
they still contain **historical warnings that G6.02 validation is pending**.
The later G6.02/G6.03 checks were completed, but directly rewriting those
files would invalidate hash-based `test-i7-release.R` checks and G6.02
manifests. The current audited G7.02 report supersedes historical status
statements for the distribution decision; synchronizing package docs is a
separate, authorized change that requires a new manifest and renewed tests.

## Gates / readiness

- `G0–G6`: frozen PASS, no algorithm reruns required absent a modified source.
- `G7.02`: local staging artifacts prepared and package file hashes verified.
- `R CMD build/check` from the newly assembled source-tree: NOT RUN here;
  R/Rscript unavailable. Do not claim tarball identity from staging.
- `GitHub 0.1.1 branch/commit/tag/release`: NOT CREATED on the official remote.
- `CRAN 0.1.0`: awaiting authoritative decision per last verified email.
- `CRAN 0.1.1` / JSS: NOT AUTHORIZED.

## Next controlled action

Run local `G7_02_APLICAR_STAGE_LOCAL.ps1` against a **clean authenticated**
checkout at base commit, inspect `git diff`, and perform a clean Windows
R 4.5.1 `R CMD build`, `R CMD check --as-cran`, `testthat` and integrity
checks on the actual Git working tree. If a new tarball's bytes differ,
record its own hash and re-homologate any changed source under the permanent
R-hub v2 contract after explicit approval. After that, request a distinct
GO/NO-GO decision for a GitHub push/tag/release.
