# Claude Code instructions

## Project context

This repository demonstrates a MySQL and Power BI analytics workflow. SQL transformation scripts are in `sql-scripts/`; the README describes the intended staging, modeling, and reporting flow. The repository name currently uses legacy SQL Server wording.

## Working agreements

- Read the target SQL script and its related `actual_*` or `clean_*` scripts before editing.
- Do not execute scripts against a live or external database. Use an explicitly approved test database.
- Preserve source data and existing transformations unless a change is requested.
- Never add credentials, connection strings with secrets, confidential datasets, or unapproved source workbooks.
- Do not assume the `.xlsx` entry or missing Power BI artifacts should be removed or created.
- Validate SQL syntax and row-grain, null, duplicate, and relationship assumptions where the database is available.
- Update the README and data-model documentation when verified behavior changes.
- Do not rename the repository or add a license without explicit approval.
