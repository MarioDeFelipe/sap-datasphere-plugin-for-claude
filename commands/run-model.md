---
description: "Find the input parameters of an Analytic Model and run it correctly"
argument-hint: "<Analytic Model> in <SPACE>"
---

# Run model

Help the user run `$ARGUMENTS`.

1. `get_asset_variables` for the model's input parameters. If it returns none, check `get_analytical_model` for a parameters entity.
2. List each parameter: name, type, whether it is required, and what it seems to mean. Mark meanings you inferred from the name.
3. Ask the user for the required values. Do not make them up.
4. Run the model with `query_analytical_data` and a small `top`. If it fails, show the error and correct the call once before asking for help.

Report the parameters, the call that worked, and the first rows.
