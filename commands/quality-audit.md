---
description: "Profile key columns of a table or view before building a dashboard on it"
argument-hint: "<asset> in <SPACE> [columns]"
---

# Quality audit

Check whether `$ARGUMENTS` is ready for a dashboard. If no columns are named, pick the likely amount, date, category and join-key columns from `get_table_schema` and tell the user which you chose.

Run `analyze_column_distribution` on each column, with `include_outliers` for amounts, and look for:

- **Amounts stored as text**: sums fail or need a cast to DECIMAL
- **Dates stored as text**: SAP often uses `YYYYMMDD`, which needs `TO_DATE` before range filters
- **Empty categories**: these rows drop out of charts split by that column
- **Empty join keys**: these rows are lost in joins

`sample_size` caps the distinct count, so do not present it as proof of uniqueness.

Report a verdict (ready, ready after fixes, or not ready), a table of columns (stored type, expected type, empty %, issue, fix), and a SELECT statement with the casts the user can copy.
