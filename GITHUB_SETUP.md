# GitHub publication of `spdid`

Account/owner: `a-chagas` (the author account used for the JRS replication).
Repository: `spdid`. Intended URL: `https://github.com/a-chagas/spdid`.
This address is **not confirmed active** until the account owner creates it.

1. Create an **empty** public `spdid` repository at https://github.com/new.
   Do not initialize README, .gitignore or LICENSE on GitHub (already included).
2. In R, run the separately supplied `I7_08_PUBLICAR_GITHUB_spdid.R`.
   Select the `spdid_0.1.0.9014_GITHUB_STAGING.zip` archive.
3. The R script unzips to a separate stage folder, checks hashes, runs `testthat`
   and `R CMD check --no-manual`, then invokes local Git to push to origin.
   It does **not** overwrite the accepted 0.1.0.9013 PATCH02 working package.
4. Authentication uses local Git Credential Manager. Never paste passwords,
   tokens or PATs into scripts or chat.
5. Confirm push on GitHub; the CI GitHub Action then tests on Ubuntu.

The stable `0.1.0` version and CRAN submission remain separate tasks.
