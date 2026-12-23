# SAP Datasphere Plugin for Claude

Work with SAP Datasphere in plain language. The plugin adds 18 skills and 8 commands that cover modeling, data flows, migration from BW, security, catalog governance and troubleshooting. In Claude Code it also starts a local MCP server with 39 tools, so Claude can explore your own tenant.

Built and maintained by Mario De Felipe. This is an independent project. It is not affiliated with, endorsed by or supported by SAP. SAP and SAP Datasphere are trademarks of SAP SE.

## Install

In Claude Code, run:

```
/plugin marketplace add MarioDeFelipe/sap-datasphere-plugin-for-claude
/plugin install datasphere@mario-defelipe
```

In Claude on the web or desktop, open **Plugins**, choose **Add > Add marketplace**, and paste `https://github.com/MarioDeFelipe/sap-datasphere-plugin-for-claude`.

## Where it works

| | Claude app | Claude Code |
|---|---|---|
| Skills and commands | Yes | Yes |
| MCP server (live access to your tenant) | On desktop, with the setup below | Yes, set up by the plugin |

## Try it

- "What spaces do we have in Datasphere, and which hold sales data?"
- "Is the CUSTOMER_REVENUE view in SALES ready for a dashboard?"
- "My replication flow fails with a data type conversion error. Help me find the cause."
- "Help me design a star schema for customer analytics."
- "How do I move our BW Process Chains to Task Chains?"

## Set up the MCP server

You need:

- [uv](https://docs.astral.sh/uv/getting-started/installation/), which downloads and runs the server
- An SAP Datasphere tenant, and permission to create an OAuth client in it

First, create the OAuth client:

1. In Datasphere, open **System > Administration > App Integration** and create an OAuth client that uses client credentials. Give its technical user access only to the spaces Claude should see.
2. Copy the client ID, client secret and token URL. The secret is shown once.

### Claude Code

Run this in Claude Code and enter the four values it asks for: tenant URL, token URL, client ID and client secret.

```
/plugin configure datasphere@mario-defelipe
```

Then start a new session.

### Claude desktop app

The app does not ask for the plugin's connection values, so add the server yourself. Open **Settings > Developer > Edit Config**, add this to `claude_desktop_config.json`, and restart the app:

```json
{
  "mcpServers": {
    "sap-datasphere": {
      "command": "uvx",
      "args": ["sap-datasphere-mcp==2.0.4"],
      "env": {
        "DATASPHERE_BASE_URL": "https://mytenant.eu20.hcs.cloud.sap",
        "DATASPHERE_TOKEN_URL": "https://mytenant.authentication.eu20.hana.ondemand.com/oauth/token",
        "DATASPHERE_CLIENT_ID": "your-client-id",
        "DATASPHERE_CLIENT_SECRET": "your-client-secret",
        "USE_MOCK_DATA": "false"
      }
    }
  }
}
```

This file holds the secret in plain text, so protect it as you would a password.

### Check it

Ask Claude to "test the Datasphere connection".

Listing or changing database users also needs the [SAP Datasphere CLI](https://www.npmjs.com/package/@sap/datasphere-cli), installed and signed in on the same computer.

## Commands

| Command | What it does |
|---|---|
| `/datasphere:daily-check` | Health check of the tenant, key spaces and data freshness |
| `/datasphere:find-data` | Finds where data lives, from a plain-English question |
| `/datasphere:impact-check` | Estimates what a field or object change would affect |
| `/datasphere:quality-audit` | Profiles columns before you build a dashboard |
| `/datasphere:governance-audit` | Snapshot of space sprawl, naming and exposure |
| `/datasphere:run-model` | Finds a model's input parameters and runs it |
| `/datasphere:explain-model` | Explains a view or Analytic Model in business terms |
| `/datasphere:exec-query` | Answers a business question from live data |

## Skills

### Exploration & Discovery

| Skill | Description |
|-------|-------------|
| **datasphere-explorer** | Guided exploration and discovery — browse spaces, search the catalog, inspect schemas, profile data quality, estimate the impact of a change, and build queries |

### Data Modeling

| Skill | Description |
|-------|-------------|
| **datasphere-view-architect** | Design Graphical and SQL views with proper semantic usage (Fact, Dimension, Text, Hierarchy), associations, persistence strategies, and performance optimization |
| **datasphere-analytic-model-creator** | Create Analytic Models for SAP Analytics Cloud with measures, dimensions, variables, currency conversion, and exception aggregation |
| **datasphere-intelligent-lookup** | Configure fuzzy matching and intelligent lookups for data harmonization across sources — matching strategies, threshold tuning, and review workflows |

### Data Integration

| Skill | Description |
|-------|-------------|
| **datasphere-data-flows** | Orchestrate replication flows (with CDC), data flows (visual ETL), transformation flows (SQL-based delta), and task chains |
| **datasphere-transformation-logic** | Generate and validate SQLScript and Python transformations — SCD Type 2, deduplication, pivoting, delta handling patterns |
| **datasphere-s4hana-import** | Import entities from SAP S/4HANA and BW/4HANA — CDS views, ODP extractors, Cloud Connector setup, and delta extraction |
| **datasphere-connections** | Create and manage 35+ connection types including SAP S/4HANA, BigQuery, Redshift, Kafka, and generic JDBC/OData connectors |

### Migration

| Skill | Description |
|-------|-------------|
| **datasphere-bw-bridge-migration** | Migrate from BW/4HANA using Shell and Remote Conversion — ADSO modeling, Process Chain to Task Chain mapping, hybrid operation, and decommissioning |

### Security

| Skill | Description |
|-------|-------------|
| **datasphere-security-architect** | Design row-level security with Data Access Controls (DAC), import BW Analysis Authorizations, configure audit policies, and integrate Identity Providers (SAML/OIDC) |

### Administration & Governance

| Skill | Description |
|-------|-------------|
| **datasphere-admin** | Space management, user and role administration, system monitoring, capacity planning, and transport operations |
| **datasphere-cli-automator** | Script spaces, users, roles, database users and Task Chain runs with SAP's official command line, including in CI/CD pipelines |
| **datasphere-data-product-publisher** | Publish data products through the Data Sharing Cockpit — product descriptions, license terms, visibility settings, and marketplace management |
| **datasphere-transport-manager** | Manage CSN/JSON transport packages — dependency checking, export/import workflows, conflict resolution, and Content Network integration |
| **datasphere-business-content-activator** | Activate pre-built SAP Business Content packages — prerequisite checking (Time Dimensions, TCUR*), LSA++ alignment, and content update management |
| **datasphere-catalog-steward** | Internal data governance — metadata enrichment, glossary term management, KPI definitions, tag taxonomies, and lineage-based impact analysis |

### Monitoring & Troubleshooting

| Skill | Description |
|-------|-------------|
| **datasphere-flow-doctor** | Diagnose and resolve errors in Data Flows, Replication Flows, and Transformation Flows — error catalogs, root cause analysis, and fix recommendations |
| **datasphere-performance-optimizer** | Analyze and optimize performance — View Analyzer, Explain Plans, persistence strategies, partitioning, storage tiering, and query tuning |

## MCP server

The plugin runs [`sap-datasphere-mcp`](https://pypi.org/project/sap-datasphere-mcp/) 2.0.4 ([source](https://github.com/MarioDeFelipe/sap-datasphere-mcp)). Its 39 tools cover:

- **Discovery**: spaces, assets, catalog search, columns
- **Metadata**: table structure, Analytic Models, input parameters
- **Queries**: read-only SQL and OData, column profiling
- **Runs**: Task Chain history and logs
- **Changes**: start a Task Chain; create, update, delete or reset the password of a database user

The full list, with parameters, is in [`mcp-tools.md`](skills/datasphere-explorer/references/mcp-tools.md).

### Limits

- The server sees objects exposed for consumption. It does not read flow definitions, view SQL, lineage, role assignments or Data Access Controls.
- Some tenants do not serve every endpoint, for example connections and the marketplace.

## Data and security

- **What it connects to**: the tenant URL and token URL you enter, and PyPI, to download the server and its Python dependencies. The author receives no data.
- **What Claude sees**: whatever the tools return, including rows from queries. Claude processes it under your own Claude plan.
- **Credentials**: Claude Code keeps the client secret in its credential store and the other three values in its settings file. With the desktop setup, all of them are in the config file you edit.
- **What it can change**: five tools change the tenant (listed under Changes above). The server labels them, so Claude can tell them apart from the 34 that only read. Keep Claude's permission prompts on for them. The database-user tools act with the sign-in of the SAP Datasphere CLI, not the OAuth client, so leave the CLI signed out if you don't need them. Creating a user or resetting a password shows the new password in the conversation.
- **Queries**: SQL tools accept SELECT statements only.
- **Masking**: the server can mask sensitive columns, but this is off by default. See the [server documentation](https://github.com/MarioDeFelipe/sap-datasphere-mcp#readme).

See [PRIVACY.md](PRIVACY.md) for details.

## Help

Report problems at [GitHub issues](https://github.com/MarioDeFelipe/sap-datasphere-plugin-for-claude/issues). Leave out tenant names, credentials and business data.

## License

MIT
