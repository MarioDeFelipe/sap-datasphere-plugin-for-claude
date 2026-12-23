# Exploration Workflows — Detailed Reference

## Connection Troubleshooting Checklist

If `test_connection` fails, walk through these steps:

1. **OAuth credentials**: Verify the client ID and secret are correct and haven't expired
2. **Token URL**: Must match the tenant's authentication endpoint (format: `https://<tenant>.authentication.<region>.hana.ondemand.com/oauth/token`)
3. **Base URL**: Must include the tenant name and region (format: `https://<tenant>.<region>.hcs.cloud.sap`)
4. **Network access**: The MCP server must be able to reach SAP BTP endpoints (check firewall/proxy)
5. **Scopes**: The OAuth client needs appropriate scopes for the APIs being called
6. **User permissions**: The technical user must have space-level read access at minimum

Common error patterns:
- `401 Unauthorized` → credentials are wrong or expired
- `403 Forbidden` → user lacks required permissions/scopes
- `Connection refused` → network/firewall issue
- `404 Not Found` → wrong base URL or tenant name

## MCP Tools

See `mcp-tools.md` in this folder for every tool, its parameters and its limits.

## Error Resolution Guide

### Common Query Errors

| Error | Likely Cause | Resolution |
|-------|-------------|------------|
| `Entity not found` | Wrong table/view name | Use `search_tables` or `get_space_assets` to find correct name |
| `Column not found` | Wrong column name | Use `get_table_schema` to verify column names |
| `Insufficient privileges` | Missing space access | Check user roles with `get_current_user` |
| `Query too complex` | SQL exceeds limits | Simplify the query, reduce joins, or use smaller result sets |
| `Timeout` | Large dataset without filters | Add WHERE clauses, use TOP/LIMIT, or aggregate first |

### OData-Specific Errors

| Error | Likely Cause | Resolution |
|-------|-------------|------------|
| `400 Bad Request` | Malformed $filter | Check OData syntax — strings need single quotes |
| `404 Not Found` | Entity not exposed | Verify the entity is exposed for consumption |
| `501 Not Implemented` | Unsupported operation | Try a different query approach (SQL vs OData) |

### Analytical Model Errors

Analytical models require proper aggregation. If you get unexpected results:
1. Check that you're using `query_analytical_data` (not relational queries) for analytical models
2. Ensure measures are being aggregated (SUM, AVG, etc.)
3. Verify dimension combinations exist in the data
