---
description: "Answer a business question from live Datasphere data, with the working shown"
argument-hint: "<business question>"
---

# Exec query

Answer `$ARGUMENTS` from live data for a reader who does not write SQL.

1. Find the right asset. Use the one the user names; otherwise search with `search_catalog`, one keyword at a time, and confirm your choice with the user.
2. Check columns and types with `get_object_definition` before writing any query.
3. Fetch with `smart_query`. Prefer grouping in the query. If the tenant rejects it, fetch rows with a limit and group them yourself.
4. Check the result: does the row count equal the limit? Then the data is cut off, so say so and do not present totals as complete. Check signs and currencies too, since payables are often negative.

Report the answer first in one sentence, then a small table, how it was calculated, how recent the data is, and any limits. Never estimate a figure you could not fetch.
