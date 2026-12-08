# CRAN submission comments — DRAFT, NOT YET SUBMITTED

## New submission

This is the first proposed CRAN submission of `spdid`, providing a researcher-
specified static spatial treatment-exposure workflow with support diagnostics,
three fixed-effects models and conditional inference. The scientific basis is
Chagas (2026), <doi:10.1111/jors.70105>. Data for the optional London ULEZ
replication are external and not bundled with the package.

## Testing evidence to complete before submission

- [PENDING] `R CMD check --as-cran` on the exact `spdid_0.1.0.tar.gz`.
- [PENDING] R-devel checks (e.g. Win-builder).
- [PENDING] Linux and macOS checks via CI / R-hub where feasible.
- [PENDING] HTML vignette build from source in a fresh environment.
- [PENDING] CRAN policy check and correction of any issues.

Historical, non-submission evidence: development `0.1.0.9014` passed 317
expectations and R CMD check `--no-manual` 0/0/0 on R 4.5.1/Windows 11.
This is NOT a substitute for testing the stable `0.1.0` tarball.

## Notes to the CRAN team

The package requires no network access at installation or package load.
Optional geospatial functions use suggested spatial packages and require
user-provided inputs. The JRS replication dataset is not bundled.

Do not submit this draft until every PENDING item is reviewed and the
results are filled in from actual logs.
