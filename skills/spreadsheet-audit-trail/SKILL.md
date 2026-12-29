---
name: spreadsheet-audit-trail
description: Inspect, clean, reconcile and analyse spreadsheet files (xlsx, csv, tsv) while preserving formulas, structure, types and the untouched source file. Use when a workbook must be checked, fixed, merged or summarised and the result has to be auditable. Not for building a financial model from scratch or for live Google Sheets editing.
---

# Spreadsheet Audit Trail

The source file is evidence. Work on a copy, keep formulas alive, and log every change so someone else can retrace it.

## Rules
1. Never overwrite the original. Save results as a new file and name what changed.
2. Profile before touching: sheets, dimensions, header row, column types, merged cells, hidden rows/columns, formulas vs values, external links.
3. Preserve types deliberately — IDs, postcodes and phone numbers stay text; dates stay dates; leading zeros are data, not formatting noise.
4. Cleaning is a logged decision, not a silent fix. Every dropped row, coerced type, filled blank and dedupe rule goes in the change log with counts.
5. Reconcile totals before and after: row counts, column sums and key totals must match, or the difference is itemised and explained.

## Procedure
1. Inventory the file and state its structure back: sheets, row/column counts, where the real header is, obvious defects (blank rows, mixed types, error cells, broken references).
2. Agree the question the analysis must answer; do not compute everything computable.
3. Clean on the copy: trim stray whitespace, standardise category spellings via an explicit mapping table, parse dates in one declared format, flag (never silently delete) outliers and duplicates.
4. Analyse with formulas where the reader may need to audit or update inputs; hard-coded values only for one-off snapshots, labelled as such.
5. Verify: spot-check several cells by hand calculation, check formula ranges cover all rows including newly added ones, confirm no error cells remain unexplained.
6. Deliver the new file plus a short change log: what was profiled, what was changed with counts, what was verified, what remains uncertain.

## Limits
- Macros are never run on an untrusted workbook; report their presence instead.
- If formulas reference external workbooks that were not supplied, mark affected cells unverifiable rather than trusting cached values.

## Output
New file, change log, and a findings summary where every number traces to a sheet and range.
