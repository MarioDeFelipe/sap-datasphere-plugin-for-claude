---
description: "Explain a Datasphere view or Analytic Model in business terms"
argument-hint: "<view or model> in <SPACE>"
---

# Explain model

Document `$ARGUMENTS` for someone who has never seen it.

1. `get_object_definition` for columns, keys, types and business labels.
2. For an Analytic Model, `get_analytical_metadata` for dimensions and measures, and `get_asset_variables` for input parameters.
3. `smart_query` with `SELECT * FROM <asset>` and `limit` 5, to show example rows. Skip this if the user does not want data read.

Report what one row represents, the fields in business language (field, business name, type, role), how to slice and measure it, required parameters, and anything to watch, such as amounts or dates stored as text. Mark any meaning you inferred rather than read from a label.
