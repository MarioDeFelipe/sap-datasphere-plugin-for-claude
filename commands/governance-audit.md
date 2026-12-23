---
description: "Snapshot of space sprawl, naming and exposure across the Datasphere tenant"
argument-hint: "[optional focus]"
---

# Governance audit

Produce a governance snapshot of the tenant, focused on `$ARGUMENTS` if given.

1. `list_spaces` for the full inventory.
2. Ask the user how their spaces are organised, or propose groups from the names (production, development and test, shared, personal) and get them confirmed. Names are the only evidence, so keep an "unclear" group.
3. Look for risks: a large share of personal or test spaces, test spaces beside production ones, gaps in a naming sequence, and near-duplicate names.
4. `get_deployed_objects` on the most sensitive spaces, to show how much is exposed there.

The tools do not return space owners, role assignments or Data Access Controls. List those as open checks instead of assuming they are fine or missing.

Report the groups with counts, a risk table (risk, severity, evidence, recommendation), a short summary for a security lead, and the three actions to take first.
