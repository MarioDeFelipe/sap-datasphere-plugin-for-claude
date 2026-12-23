# MCP Tools

The plugin's server, `sap-datasphere-mcp` 2.0.4, offers these 39 tools. Parameters marked `*` are required.

The server reads what a tenant exposes for consumption. Objects that are not exposed, such as Data Flows, Replication Flows and unexposed views, do not appear. Some tenants do not serve every endpoint (`list_connections` and `browse_marketplace` are common gaps): if a tool fails or returns HTML, say so and use another route. Never fill the gap with invented results.

## Connection and identity

- `test_connection`: no parameters
- `get_current_user`: no parameters
- `get_available_scopes`: no parameters
- `get_tenant_info`: no parameters

## Spaces and catalog

`search_catalog` and `search_tables` match keywords. Search one term at a time instead of passing a sentence.

- `list_spaces`: `include_details`
- `get_space_info`: `space_id`*
- `get_space_assets`: `space_id`*, `filter_expression`, `top`, `skip`
- `list_catalog_assets`: `select_fields`, `filter_expression`, `top`, `skip`, `include_count`
- `search_catalog`: `query`*, `top`, `skip`, `include_count`, `include_why_found`, `facets`, `facet_limit`
- `search_tables`: `search_term`*, `space_id`
- `find_assets_by_column`: `column_name`*, `space_id`, `max_assets`, `case_sensitive`
- `get_asset_details`: `space_id`*, `asset_id`*, `expand_fields`
- `get_asset_by_compound_key`: `space_id`*, `asset_id`*
- `browse_marketplace`: `category`, `search_term`

## Structure and metadata

`get_object_definition` returns columns, keys, types and labels of an exposed object. It does not return view SQL, flow logic or lineage.

- `get_table_schema`: `space_id`*, `table_name`*
- `get_object_definition`: `space_id`*, `object_id`*, `include_full_definition`, `include_dependencies`
- `get_relational_metadata`: `space_id`*, `asset_id`*, `map_to_sql_types`
- `get_relational_entity_metadata`: `space_id`*, `asset_id`*, `include_sql_types`
- `get_analytical_metadata`: `space_id`*, `asset_id`*, `identify_dimensions_measures`
- `get_analytical_model`: `space_id`*, `asset_id`*, `include_metadata`
- `get_asset_variables`: `space_id`*, `asset_id`*
- `get_deployed_objects`: `space_id`*, `object_types`, `runtime_status`, `include_metrics`, `top`, `skip`
- `list_relational_entities`: `space_id`*, `asset_id`*, `top`
- `list_analytical_datasets`: `space_id`*, `asset_id`*, `top`, `skip`

## Queries and profiling

All are read-only. `smart_query` and `execute_query` take SQL SELECT statements, not plain English.

- `smart_query`: `space_id`*, `query`*, `mode`, `limit`, `include_metadata`, `fallback`
- `execute_query`: `space_id`*, `sql_query`*, `limit`
- `query_relational_entity`: `space_id`*, `asset_id`*, `entity_name`*, `filter`, `select`, `top`, `skip`, `orderby`
- `query_analytical_data`: `space_id`*, `asset_id`*, `entity_set`*, `select`, `filter`, `orderby`, `top`, `skip`, `count`, `apply`
- `analyze_column_distribution`: `space_id`*, `asset_name`*, `column_name`*, `sample_size`, `include_outliers`

## Connections and runs

`get_task_history` needs the technical name of the Task Chain or object.

- `list_connections`: `connection_type`
- `get_task_status`: `task_id`, `space_id`
- `get_task_history`: `space_id`*, `object_id`*
- `get_task_log`: `space_id`*, `log_id`*, `detail_level`
- `list_database_users`: `space_id`*, `output_file`

## Tools that change the tenant

Confirm with the user before calling any of these, and never set `force` on `delete_database_user` until they have confirmed. The database-user tools, including `list_database_users`, need the SAP Datasphere CLI installed and signed in on the same computer.

Creating a user or resetting a password returns the new password in the tool result. Tell the user before you call either tool, do not repeat the password in your answer, and advise them to store it safely.

- `run_task_chain`: `space_id`*, `object_id`*
- `create_database_user`: `space_id`*, `database_user_id`*, `user_definition`*, `output_file`
- `update_database_user`: `space_id`*, `database_user_id`*, `updated_definition`*, `output_file`
- `reset_database_user_password`: `space_id`*, `database_user_id`*, `output_file`
- `delete_database_user`: `space_id`*, `database_user_id`*, `force`
