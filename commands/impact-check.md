---
description: "Estimate what a field or object change would affect before you make it"
argument-hint: "<field or object> in <SPACE>"
---

# Impact check

Estimate what changing or retiring `$ARGUMENTS` would affect. If no space is given, ask for it.

The tools do not return lineage. This check infers dependencies from shared columns and names, so call the result an estimate and tell the user to confirm it in the Impact and Lineage Analysis view.

1. `get_object_definition` on the target. For a field, note its type, label and whether it is a key. A key carries the most risk because joins depend on it.
2. `find_assets_by_column` for the field, limited to the space. If it returns nothing, list the space with `get_space_assets` and check related objects one by one.
3. `get_object_definition` on each candidate. Record how it uses the field: key, dimension, measure or attribute.

Report the target, a table of possibly affected objects (object, type, use, severity, evidence), what you could not check, and suggested migration steps. End with a clear recommendation: go, go with conditions, or wait.
