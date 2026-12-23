---
name: "SAP Datasphere CLI Automator"
description: "Automate SAP Datasphere administration with the official datasphere command line. Use this skill to script spaces, users, roles, database users, connections, TLS certificates or Task Chain runs, or to add Datasphere steps to a CI/CD pipeline."
---

# SAP Datasphere CLI Automator

Help the user script SAP Datasphere with SAP's own command line, `@sap/datasphere-cli`.

## The rule that matters most

**Never write a command from memory.** The CLI downloads its commands from the user's tenant after login, so they differ by tenant version. Only `config`, `login` and `logout` are built in. For anything else:

1. Use the commands in `references/cli-reference.md`, which were checked against SAP sources.
2. For any other command or option, ask the user to run `datasphere <command> --help` and build the command from that output.
3. If neither is available, say that the command is unconfirmed instead of guessing.

There is no `config init`, no `create-bulk` command and no `--dry-run` option in the checked sources. Do not offer them.

## Set up

```bash
npm install -g @sap/datasphere-cli
datasphere config host set https://mytenant.eu10.hcs.cloud.sap
datasphere login
datasphere --help
```

`login` asks for the client ID, client secret, authorization URL and token URL of an OAuth client. An administrator creates it in **System > Administration > App Integration**. For a person, use an OAuth client for interactive usage. For a pipeline, use one that supports the client credentials flow.

The CLI needs the same privileges as the app: what the user cannot do in the Datasphere interface, the CLI cannot do either.

## Work in this order

1. **Read first.** Export what exists before changing it, for example `datasphere spaces read --space SALES`. Keep that file as the backup.
2. **Edit a copy.** Change only what the task needs. Use the exported file as the template rather than writing JSON field names from memory.
3. **Test on one item** in a development tenant.
4. **Show the user the exact commands and files** before anything that creates, changes or deletes.
5. **Loop for bulk work.** Run one command per item, stop on the first error and log each result.
6. **Read again** and compare with what was asked for.

### Bulk pattern

```bash
#!/usr/bin/env bash
set -euo pipefail
for file in spaces/*.json; do
  echo "Applying $file"
  datasphere spaces create --file-path "$file"
done
```

`spaces create` also updates a space that already exists, so check the space IDs in the files before running this.

## Pipelines

Keep the OAuth values in the pipeline's secret store. Write them to a temporary secrets file, log in with it, and delete it at the end.

```yaml
- name: Install the CLI
  run: npm install -g @sap/datasphere-cli@2026.24.0
- name: Log in
  run: |
    printf '%s' "$DATASPHERE_SECRETS" > secrets.json
    datasphere login --host "$DATASPHERE_HOST" --secrets-file secrets.json --authorization-flow client_credentials --force
  env:
    DATASPHERE_HOST: ${{ vars.DATASPHERE_HOST }}
    DATASPHERE_SECRETS: ${{ secrets.DATASPHERE_SECRETS }}
- name: Apply spaces
  run: for f in spaces/*.json; do datasphere spaces create --file-path "$f"; done
- name: Clean up
  if: always()
  run: rm -f secrets.json && datasphere logout
```

- Pin the CLI version, and update it when Datasphere updates.
- Run against development on every change. Require approval before production.
- Never print secrets. `datasphere config secrets show` prints them, so keep it out of pipelines.

## Things to warn about

- Deleting a space, user or database user cannot be undone from the CLI. Export first and get a clear yes.
- `datasphere dbusers password reset` breaks anything that still uses the old password.
- Database users in a space definition file are ignored. Use the `dbusers` commands.
- `spaces create` and `spaces delete` do not support file spaces (SAP HANA Data Lake Files).

## When something fails

- **Unknown command**: refresh the command list with `datasphere config cache init`, and check the version with `datasphere --version`.
- **Login or permission error**: check the host, the OAuth client type and the user's role. `datasphere config secrets check` tests a secrets file.
- **No clear error**: run the command again with `LOG_LEVEL=5`. Use `6` for a full trace, which SAP support asks for (component DS-API-CLI). Remove secrets before sharing a log.

## MCP tools or CLI?

Use the MCP tools to look around: `list_spaces`, `get_space_info`, `list_database_users`. Use the CLI for repeatable changes that belong in version control.
