# Gate I7 — publication readiness (2026-12-07)

**Status: two metadata decisions resolved, GitHub repository creation pending.**

1. **Software license: APPROVED.** The author selected GNU GPL version 3
   (`License: GPL-3`). The full text is included in `LICENSE`. Verify rights
   to any third-party material independently.
2. **Maintainer: APPROVED.** The authorized maintainer address is
   `achagas@usp.br` in `Authors@R`.
3. **Repository: PENDING EXTERNAL CREATION.** Intended repository:
   `https://github.com/a-chagas/spdid`. The corresponding `DESCRIPTION` URL
   and issue tracker are forward-looking until the repository has actually
   been created and populated. Do not claim it already exists.
4. **Technical revalidation: PENDING.** The baseline 0.1.0.9013 PATCH02
   passed the technical audit on Windows 11 / R 4.5.1. This staging candidate
   0.1.0.9014 has metadata, citation, and release test changes. Rerun
   testthat and R CMD check before public push; confirm 36/36 frozen hashes.
5. **External data:** Original ULEZ/JRS data are not bundled. Do not copy them
   to the GitHub repository; respect their original terms and provenance.
6. **Stable version/CRAN:** No v0.1.0 Git tag and no CRAN release are authorized
   by successful GitHub creation alone. These are subsequent decisions.

The JRS publication replication repository remains a separate read-only
scientific reference, not the package repository.
