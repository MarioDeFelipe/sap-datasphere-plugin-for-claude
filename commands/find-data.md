---
description: "Find where data lives across Datasphere spaces, starting from a plain-English question"
argument-hint: "<what you are looking for>"
---

# Find data

Answer "where is the data for `$ARGUMENTS`?" across all spaces the connection can see.

1. Break the request into single keywords. "Supplier spend and payment terms" becomes `supplier`, `spend`, `amount`, `payment`, `terms`. A full sentence usually returns nothing.
2. Run `search_catalog` and `search_tables` once per keyword.
3. Merge the results, remove duplicates and note the space of each asset.
4. Rank by fit. Prefer curated views and Analytic Models over raw tables, and shared spaces over personal ones.
5. Confirm the first choice with `get_object_definition`: do its columns match the request?

Report a ranked shortlist (asset, space, type, why it fits), the keywords you searched, and the one asset you recommend. Mention likely duplicates in other spaces.
