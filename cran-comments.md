# CRAN comments — spdid 0.1.1, PRIVATE DRAFT (NOT SUBMITTED)

## Submission sequence

`spdid` 0.1.0 was submitted to CRAN on 2026-12-08. The latest verified
pretest communication reported automatic checks completed and manual
inspection pending. **Do not submit 0.1.1 while 0.1.0 has no confirmed
manual decision.** This draft does not change or withdraw the earlier
submission and is NOT an official CRAN response.

## Proposed future update: changes since 0.1.0

- Optional scalable weighted FWL diagnostic with preserved dense default.
- Optional same-exposure treatment contrast delta_D(s) in unrestricted models,
  using the complete coefficient covariance matrix.
- Explicit descriptive overlap/support checks; no silent sample exclusion.
- Updated tests, documentation and reproducibility guidance.

## Verified test evidence for the G6.02 release candidate

- Windows 11, R 4.5.1: `R CMD check --as-cran` exit 0,
  zero errors, zero warnings, one NOTE: `New submission`.
- R-hub v2 G6.03 (2026-12-11): Atlas/R-devel, Linux/R-devel,
  macOS ARM64/R-devel, Ubuntu/R-release all `Status: OK`.
  Testthat per runner: 576 PASS, 0 FAIL, 0 WARN, 2 SKIP.
- SKIPs require external ULEZ datasets (not bundled or redistributed).
- Exact G6.02 tarball SHA-256:
  `9d51a157522cff6aa2f1f848f147a3b52129a9862a3df6a9d62503985539144d`.

## Unresolved before any CRAN action

- [ ] Authoritative CRAN decision concerning 0.1.0 documented.
- [ ] Approval for a 0.1.1 submission explicitly granted.
- [ ] Final exact tarball identified and all resulting source changes checked.
- [ ] CRAN policy and release notes reviewed at submission time.

Scientific reference: Chagas (2026), <doi:10.1111/jors.70105>.
The package provides researcher-chosen static exposure mapping and diagnostics,
not a guarantee of causal identification. Dynamic estimators/spatial HAC are
outside the current release. External ULEZ data are not included.
