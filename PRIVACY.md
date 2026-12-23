# Privacy policy

This policy covers the SAP Datasphere plugin for Claude and the `sap-datasphere-mcp` server it starts. Both are maintained by Mario De Felipe.

Last updated: 23 December 2026

## What the author collects

Nothing. The plugin and the server send no usage data, credentials or business data to the author.

## Where your data goes

- **Your SAP Datasphere tenant.** The server runs on your computer and connects to the tenant URL and token URL you enter, with the OAuth client you created. SAP handles those requests under your organisation's agreement with SAP.
- **Claude.** Tool results, which can include business or personal data from your tenant, are passed to Claude so it can answer you. Anthropic handles them under the terms and settings of your Claude plan.
- **PyPI.** `uv` downloads the server and its dependencies from the Python Package Index, which sees an ordinary download request.

## What is stored

- Claude Code stores the client secret in its credential store and the other connection values in its settings file, until you remove the plugin's configuration. If you add the server to the Claude desktop app yourself, all four values are in plain text in its configuration file.
- The server keeps its cache and usage counters in memory. They are gone when it stops.
- The server writes log messages, which Claude Code may keep on your computer.
- If you create a database user or reset its password, the new password is part of the tool result. Claude receives it, and it stays in the conversation.

## Your choices

- Limit what Claude can read by limiting the spaces and scopes of the OAuth client.
- Revoke access at any time by deleting the OAuth client in Datasphere.
- The server can mask sensitive columns before results reach Claude. This is off by default.

The plugin is a business tool and is not intended for people under 18.

## Contact

Open an issue at https://github.com/MarioDeFelipe/sap-datasphere-plugin-for-claude/issues. Leave out credentials and business data.
