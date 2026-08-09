# Inventory CSV Audit — Historical Sample

A CSV-only diagnostic for operators who want to inspect stockout exposure and
reorder risk without installing an app or sharing store credentials.

## Free usability test

Provide a sanitized export matching `blank-input.csv`. The first diagnostic is
one page and answers:

- where observed sales may be suppressed by stockout exposure;
- which SKUs deserve manual reorder review;
- which fields are missing for a defensible operational forecast; and
- which conclusions the export cannot support.

No savings, demand recovery, or forecast-performance promise is implied. A paid
continuation, if useful, is scoped separately before any work that can cost the
buyer or Darwin money.

## Files

- `blank-input.csv` — minimum operator-supplied columns; identifiers may be
  pseudonymous.
- `historical-output-sample.csv` — four rows from a 50,000-series public-data
  demonstration, included to show format only.
- `ATTRIBUTION-AND-LIMITATIONS.txt` — source, license, and exact claim boundary.

The historical sample covers 2024-06-26 through 2024-07-02. Its retained SSA
forecast matched six published WAPE/WPE anchors at four decimals but did not
preserve exact official pandas semantics; its status is
`ANCHOR_PASS_PROTOCOL_NOT_EXACT`.

To test whether the format is useful with current data, open an issue without
attaching data. Never post customer information, credentials, or a private CSV
to a public issue.

