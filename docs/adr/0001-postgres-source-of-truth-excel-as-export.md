# ADR 0001: Postgres is the source of truth; Excel and Google Sheets are generated views

- **Status:** Accepted
- **Date:** 2026-12-14

## Context
The user's current system is a local Excel workbook: one sheet per month, one column per
category, and formulas for totals and balances. Two options were considered for the app:
(1) use a Google Sheet in the user's Drive as the data store; (2) keep data in the app's own
database and export Excel on demand.

## Decision
Store every transaction as one normalized row in PostgreSQL. The Excel workbook (with live
formulas) and the optional Google Sheet are **projections** generated from the database by
an export engine driven by a per-user `ExportTemplate`.

## Consequences
- ✅ Constraints, transactions, indexes, fast queries, and one place to fix bugs. The
  hand-copied formula errors in the legacy workbook cannot recur.
- ✅ Layout changes (new category column, renamed sheets) re-render the history without migrating data.
- ✅ Sheets API quotas and outages affect only sync, never capture.
- ❌ Edits made directly in the exported file or the Google Sheet are not read back (one-way sync).
  An explicit "import changes" flow is future scope.
- ❌ We have to build and maintain the export engine (also a learning goal).

## Alternatives rejected
- **Google Sheets as the database:** write quotas, no transactions or constraints, slow reads,
  and users can break the schema by editing it.
- **Writing into the user's local Excel file:** browsers sandbox the file system. It's not
  feasible without per-file permission, and it's fragile.
