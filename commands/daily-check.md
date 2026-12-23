---
description: "Morning health check of the SAP Datasphere tenant: access, landscape, key spaces and data freshness"
argument-hint: "[optional: spaces to focus on]"
---

# Daily check

Run a read-only health check and write a short status report. Focus on the spaces in `$ARGUMENTS`. If none are given, ask which spaces matter most, and continue with the tenant-wide steps if the user has no preference.

1. **System**: `get_tenant_info`. Report the tenant, region and status.
2. **Access**: `get_current_user`. Report the identity and flag a token that expires within the hour.
3. **Landscape**: `list_spaces`. Report the total, and group spaces by any naming convention you can see. Say that the grouping comes from names.
4. **Key spaces**: `get_deployed_objects` for each focus space. Report object counts. If the runtime status is "Unknown", report that rather than guessing.
5. **Freshness**: ask for one table or view with a date column per focus space, or propose one from step 4. Read a few rows with `smart_query` and report the latest date in that sample. A sample does not prove the overall latest date, so say it is a sample.
6. **Runs**: only if the user gives a Task Chain name, `get_task_history`, then `get_task_log` for each failed run.

Report:
- one overall line: green, amber or red, with the reason
- access, landscape and key spaces, with counts
- freshness for each table checked
- actions needed, or "No action required"
