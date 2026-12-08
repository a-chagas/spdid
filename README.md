# `spdid` — spatial treatment and exposure designs

[Journal of Regional Science paper](https://doi.org/10.1111/jors.70105) | [Read-only scientific replication reference](https://github.com/a-chagas/treatment-exposure-spatial-counterfactuals)

`spdid` implements the **static** treatment/exposure/spatial-counterfactual
workflow of the JRS framework. It constructs an explicitly chosen exposure
mapping, distinguishes a unit's own treatment from neighbors' treatment,
diagnoses econometric support, estimates three static fixed-effect models
using `fixest`, and reports cluster-based inference and conditional effects.
It does **not** establish the validity of a causal exposure mapping.

**Release preparation (2026-12-07):** The first `0.1.0` source release
candidate is staged separately from the GitHub development branch. The GitHub
`main` history was published at commit `85c2320` with development version
`0.1.0.9014` (317 passing tests and a clean `R CMD check --no-manual` on
Windows R 4.5.1). The stable source candidate requires **new** testing with
`R CMD check --as-cran`, cross-platform checks, and a separately approved
GitHub tag. No CRAN acceptance or formal v0.1.0 release is claimed.

## Installation and optional packages

For development from the source directory:

```r
pkgload::load_all("path/to/spdid", reset = TRUE)
testthat::test_local("path/to/spdid")
```

`fixest` is needed for estimation/inference; `Matrix` for sparse inputs;
`sf` and `spdep` for geospatial construction; `ggplot2` for optional maps.
The package retains lightweight dependencies and checks optional capabilities
before use. No alternative estimator is silently selected.

## Core workflow

```r
library(spdid)
p <- expand.grid(id = c("A", "B"), time = 1:3,
                 KEEP.OUT.ATTRS = FALSE, stringsAsFactors = FALSE)
p$D <- as.integer(p$id == "A" & p$time >= 2)
ids <- c("A", "B")
W <- matrix(c(0, 1, 1, 0), nrow = 2, byrow = TRUE,
            dimnames = list(ids, ids))
d <- exposure_design(p, unit = "id", time = "time", treatment = "D")
m <- exposure_map(W = W, receiver_ids = ids, source_ids = ids,
                  normalization = "row", mechanism = "Synthetic example",
                  justification = "Illustrate a declared neighbor mechanism")
d <- add_exposure(d, m)
print(d$exposure$states$data)
```

This two-unit example **illustrates exposure mapping only** and is not large
enough to estimate the unrestricted model. For a full synthetic regression with FE, support, inference and effects,
see `vignette("spdid-static-workflow", package = "spdid")` or run:

```r
source("path/to/spdid/inst/validation/I7_02_SYNTHETIC_WORKFLOW.R")
ans <- spdid_i7_synthetic_workflow()
print(ans$coefficient_table)
print(ans$wald)
```

## Estimation and inference

```r
# `design` below must have outcome log_y and have exposure attached.
# Explicit station and time fixed effects are required for the ULEZ benchmark.
fit <- estimate_exposure(design, outcome = "log_y", model = "unrestricted",
                         fixed_effects = c("code", "month"))
fit <- exposure_inference(fit, cluster = "code", ci_method = "jrs_1.96")
fit <- exposure_tests(fit)
fx <- exposure_effects(fit, s = c(0.5, 1),
     population = "Researcher-declared exposed stations",
     scale = "percent_exact", outcome_is_log = TRUE)
fx$effects$results
```

The restricted model uses `(D, S)`, the unrestricted `(D, D*S, (1-D)*S)`,
and the no-exposure model `D` alone. No model is selected automatically.
`exposure_tests()` tests equality of the two exposure slopes using the joint
covariance; failure to reject is **not** equivalence. Conditional effects are
not population-wide policy aggregates.

## ULEZ example — external data are opt-in

The package contains **no raw or processed London ULEZ data**. To run a
self-contained demonstrative workflow from the original processed data and a
read-only canonical 3-km W, see
[`inst/validation/README_I7_WORKFLOWS.md`](inst/validation/README_I7_WORKFLOWS.md).
It requires `SPDID_ULEZ_DATA_DIR` plus the canonical replication directory,
not a network connection or regeneration of the JRS scripts. It does not
recompute the dynamic or alternative-mapping figures.

For the I6 frozen empirical audit and its separate accepted evidence, see
[`inst/validation/README_I6_STATIC_ULEZ.md`](inst/validation/README_I6_STATIC_ULEZ.md).
The original I6.05 audit remains pinned to the 0.1.0.9012 baseline. It is
retained unchanged for provenance and should not be invoked as a fresh
0.1.0.9013 validation without an explicitly documented version guard update
and independent output location.

## Scope and caveats

- `W` represents **receiver-from-source** exposure and is chosen for
  substantive reasons. `S = W D`, and states `00/01/10/11` are descriptive.
- Fully conditional FWL support and `N_eff` are **identification concentration
  diagnostics**, not automatically selected controls or corrected clusters.
- Default inference clusters by the physical observation unit. Two-way
  clustering requires an explicit request. Conley, spatial block bootstrap,
  time-varying W, stacked dynamics and automatic alternative-mapping selection
  are **outside the 0.1.0 MVP** (roadmap 0.5.0).
- The 24 outputs of the overall JRS replication were inventoried, not all
  reproduced: I6 validated the **static 3-km ULEZ subset** and numerical
  figure inputs, not pixel identity.

## Attribution, release gates and governance

Scientific basis: *Treatment, Exposure, and Spatial Counterfactuals in Regional
Policy Evaluation: A Framework for Impact Analysis with Spatial Spillovers*,
*Journal of Regional Science*, DOI 10.1111/jors.70105.

**GPL-3 and maintainer email `achagas@usp.br` are approved.** The
source code is available at `https://github.com/a-chagas/spdid`. Historical
I7 release audits are pinned to development snapshots; the stable candidate
requires the separate `--as-cran` preflight. The JRS replication remains a
read-only benchmark. Scientific identification assumptions are **not**
certified by software checks.

## GitHub, CRAN and article

Repository: <https://github.com/a-chagas/spdid>. The first public source
commit is published; the stable tag `v0.1.0`, CRAN submission and an article
for *The R Journal* are separate publication gates. To install development:

```r
remotes::install_github("a-chagas/spdid", upgrade = "never")
```

Once a stable tag exists, an explicit ref may be used:
`remotes::install_github("a-chagas/spdid@v0.1.0")`. Do not use this ref
before the tag has been created and independently verified.
