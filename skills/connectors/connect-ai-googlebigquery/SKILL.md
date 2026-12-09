---
name: connect-ai-googlebigquery
description: Use when querying Google BigQuery data through CData Connect AI. Covers how BigQuery projects, datasets and tables map to Connect AI catalogs, schemas and tables, case rules for names, ARRAY and BOOL columns, BigQuery functions that pass through, cost-aware querying, large result sets, and the driver's stored procedures. Composes on top of the connect-ai-base skill.
license: MIT
metadata:
  author: CData Software
  version: "1.0"
  connector: GoogleBigQuery
  family: database
---

# CData Connect AI: Google BigQuery Skill

## ⚠️ Prerequisites: load these first
- [ ] connect-ai-base skill

Before proceeding, locate and read the connect-ai-base skill. If it is not available in the current environment (not loaded, not enabled, or not installed), stop immediately. Do not proceed with the task. Tell the user that the connect-ai-base skill is required and ask them to install and enable it before continuing.

This skill provides Google BigQuery-specific guidance for querying BigQuery data through CData Connect AI. It composes on top of the `connect-ai-base` skill, which handles the discovery workflow, error recovery, SQL dialect, and query naming convention.

## Precedence

This skill replaces `getInstructions` for the Google BigQuery driver. Do not call `getInstructions` for BigQuery; the guidance it provides is already incorporated here. Proceed directly to schema discovery (`getSchemas` / `getTables` / `getColumns`) after identifying the BigQuery connection via `getCatalogs`.

## Schema

BigQuery is a multi-schema driver. The mapping is:

| BigQuery | Connect AI | Example |
|---|---|---|
| Project | Fixed by the connection (not part of the name) | |
| Dataset | Schema | `your_dataset` |
| Table or view | Table | `events` |

```sql
SELECT [event_id], [created_at]
FROM [YourBigQueryConnection].[your_dataset].[events]
LIMIT 10
```

Call `getSchemas` to list the datasets the connection can see. A connection usually exposes one project; to reach another project, the admin configures a separate connection.

## Query Process

1. **List datasets.** `getSchemas` on the connection. Each schema is a BigQuery dataset.
2. **Find the table.** `getTables` with a `tableName` filter (`'%order%'`) rather than listing a whole dataset. `TABLE_TYPE` tells tables from views.
3. **Read the columns.** `getColumns` before the first query against a table. Watch for ARRAY columns, which `getColumns` reports as `VARCHAR` (see *ARRAY columns*).
4. **Query small first.** Narrow column lists, a date filter, and `LIMIT`. Aggregate in SQL instead of pulling rows (see *Cost and result size*).

## Names and Case Rules

Dataset and table names are **case-sensitive**. Column names are **not**.

| Query | Result |
|---|---|
| `[your_dataset].[Events]` when the table is `events` | `[404] Not found: Table <project>:your_dataset.Events was not found in location US` |
| `[YOUR_DATASET].[events]` when the dataset is `your_dataset` | `[403] Access Denied: Table <project>:YOUR_DATASET.events: User does not have permission to query table ..., or perhaps it does not exist` |
| `SELECT [EVENT_ID]` when the column is `event_id` | Works |

A wrong-case dataset name returns **403 Access Denied**, not 404. Treat a 403 on a table you expect to read as a likely name problem first: copy the dataset and table names exactly from `getSchemas` and `getTables` and retry once before concluding that permissions are missing.

## Column Types

### ARRAY columns

BigQuery `ARRAY<...>` columns (for example `ARRAY<STRING>`) appear in `getColumns` as `VARCHAR`, and their values come back as JSON text such as `["red","blue"]`. They are still arrays inside BigQuery, so string operators fail on them:

| Expression | Result |
|---|---|
| `WHERE [tags] LIKE '%x%'` | `[400] No matching signature for operator LIKE for argument types: ARRAY<STRING>, STRING` |
| `CAST([tags] AS VARCHAR)` | `[400] Invalid cast from ARRAY<STRING> to STRING` |
| `CONCAT([tags], '')` | `[400] Invalid cast from ARRAY<STRING> to STRING` |
| `ARRAY_TO_STRING([tags], ',') LIKE '%x%'` | **Works** |

Use BigQuery's `ARRAY_TO_STRING` to filter or group on an array column:

```sql
SELECT ARRAY_TO_STRING([tags], ',') AS tag_list, COUNT(*) AS n
FROM [YourBigQueryConnection].[your_dataset].[accounts]
GROUP BY ARRAY_TO_STRING([tags], ',')
ORDER BY n DESC
LIMIT 20
```

An empty array returns an empty string from `ARRAY_TO_STRING`, not `NULL`.

When a `VARCHAR` column's sample values look like `["..."]`, treat it as an array and use `ARRAY_TO_STRING`.

### BOOL columns

- Filters work with either form: `WHERE [is_active] = true` and `WHERE [is_active] = 1` return the same rows.
- `SUM([is_active])` fails: `[400] No matching signature for aggregate function SUM. Argument types: BOOL`.
- Count true values with `COUNTIF([is_active])` or `SUM(CASE WHEN [is_active] = true THEN 1 ELSE 0 END)`.

### TIMESTAMP and DATE columns

- A date literal compares against a TIMESTAMP column: `WHERE [created_at] >= '2026-12-01'` works.
- For user-supplied values, pass a parameter typed `TIMESTAMP` with an explicit offset (`2026-12-01T00:00:00Z`), as the base skill describes.
- Results are in UTC.

## BigQuery Functions

The driver passes BigQuery Standard SQL functions it does not handle itself through to BigQuery. Verified: `ARRAY_TO_STRING`, `COUNTIF`. When a portable SQL-92 form fails on a BigQuery type (arrays, BOOL aggregates), try the BigQuery-native function before pulling rows into the client.

## Cost and Result Size

BigQuery bills on-demand queries by bytes scanned, so query shape matters more here than on most connectors.

- **Select only the columns you need.** BigQuery is columnar; each extra column adds bytes scanned. Avoid `SELECT *`.
- **`LIMIT` does not reduce bytes scanned** on a non-clustered table; BigQuery reads the selected columns in full before limiting. Use a filter on the table's partition column (often a date) to scan less.
- **Aggregate in SQL.** `COUNT`, `COUNT(DISTINCT ...)`, `GROUP BY` and `COUNTIF` return a few rows instead of millions.
- **Large results can stop mid-transfer.** A multi-megabyte result can end with `Response ended prematurely` and no rows. When you need row-level data from a large table, split the query by date window (one week or one month per query) or aggregate first.
- **Confirm before broad scans.** If the user asks for something that would scan a large table without a partition filter, say so and propose a narrower window.

## Stored Procedures

Discover with `getProcedures` on a dataset, then `getProcedureParameters` before `executeProcedure`. The list mixes driver procedures with any **routines defined in that dataset**, which appear with a `null` description. Run a dataset routine only when the user names it.

Driver procedures:

| Procedure | Purpose |
|---|---|
| `InsertJob` | Start a query job whose results can be selected later. Use for long-running queries. |
| `GetJob` | Read a job's configuration and state. |
| `CancelJob` | Cancel a running job. |
| `InsertLoadJob` | Load data from Google Cloud Storage into an existing table. |
| `DeleteTable` | Delete a table. Irreversible. |
| `UploadObject` / `DeleteObject` | Upload or delete a Cloud Storage object. |

`DeleteTable`, `DeleteObject` and `InsertLoadJob` change data. Confirm the exact target with the user before running them.

## BigQuery-Specific Conventions

1. Always qualify as `[Connection].[dataset].[table]`, with the dataset and table names in their exact case.
2. A 403 on a table you expect to read is often a case mismatch in the dataset name.
3. Array columns look like `VARCHAR` with JSON-array values; use `ARRAY_TO_STRING` to filter or group on them.
4. Count booleans with `COUNTIF`, not `SUM`.
5. Narrow columns and filter on the partition column; `LIMIT` alone does not cut cost.
6. Split large row pulls by date window, or aggregate in SQL.
