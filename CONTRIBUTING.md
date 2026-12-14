# Contibuting

Thank you for helping keep Black Belt Broadband data accurate.

## Repoting a data error
Open an issue using the **Data correction** template and include a source for the correct figure.

## Proposing a change by pull request
1. Edit `data/broadband-coverage.csv` on a new branch.
2. Recalculate `covering_pct` as households_25_3_mbps / households * 100, to one decimal place.
3. Open a pull request that link the issue (`Fixes #N`) and cites your source.

## Never include personal data
No household names, street addresses or phone numbers. County-level totals only.

By contributing you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
