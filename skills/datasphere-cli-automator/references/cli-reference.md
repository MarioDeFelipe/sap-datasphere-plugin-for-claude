# Datasphere CLI reference

Checked in December 2026 against `@sap/datasphere-cli` 2026.24.0 and SAP's public documentation. The tenant decides which commands exist, so confirm options with `--help` before running anything.

Full documentation: [Accessing SAP Datasphere via the Command Line](https://help.sap.com/docs/SAP_DATASPHERE/d0ecd6f297ac40249072a44df0549c1a/3f9a42ccde6b4b6aba121e2aab79c36d.html)

## Built into the CLI

| Command | What it does |
|---|---|
| `datasphere login` | Logs in with an OAuth client |
| `datasphere logout` | Removes the stored login |
| `datasphere config host set <host>` | Sets the default tenant |
| `datasphere config host show` / `clean` | Shows or clears the default tenant |
| `datasphere config cache init` / `clean` / `show` | Downloads, clears or lists the tenant's commands |
| `datasphere config secrets show` / `refresh` / `reset` / `check` | Works with the stored OAuth values |
| `datasphere config passcode-url` | Shows the passcode page |

Useful `login` options: `--host`, `--client-id`, `--client-secret`, `--authorization-url`, `--token-url`, `--secrets-file`, `--authorization-flow` (`authorization_code` or `client_credentials`), `--force`. Prefer `--secrets-file` to a secret on the command line, which can end up in shell history.

### Secrets file

```json
{
  "tenantUrl": "https://mytenant.eu10.hcs.cloud.sap",
  "client_id": "...",
  "client_secret": "...",
  "authorization_url": "https://mytenant.authentication.eu10.hana.ondemand.com/oauth/authorize",
  "token_url": "https://mytenant.authentication.eu10.hana.ondemand.com/oauth/token"
}
```

## Provided by the tenant

| Group | Covers |
|---|---|
| `datasphere spaces` | Spaces, space users and connections |
| `datasphere users` | Datasphere users |
| `datasphere global-roles`, `datasphere scoped-roles` | Roles, and who and which spaces they cover |
| `datasphere dbusers` | Database users of a space |
| `datasphere objects` | Modeling objects: list, read and delete |
| `datasphere tasks` | Task Chain runs and logs |
| `datasphere configuration` | TLS server certificates |
| `datasphere workload` | Space priorities |

### Confirmed examples

```bash
# Spaces
datasphere spaces list
datasphere spaces read --space SALES
datasphere spaces create --file-path space.json

# Users
datasphere users list
datasphere users create --file-path users.json

# Database users
datasphere dbusers list --space SALES
datasphere dbusers password reset --space SALES --databaseuser JEFF

# Roles
datasphere scoped-roles list

# Task Chains
datasphere tasks chains run --space SALES --object LOAD_CHAIN
```

For update and delete commands, connections, certificates and workload, get the exact options from `--help`.

## Files

- A space definition file can be up to 25 MB.
- Its `dbusers` section is deprecated and ignored.
- Start from the output of `datasphere spaces read` rather than a blank file.

## Environment variables

| Variable | Use |
|---|---|
| `LOG_LEVEL` | 1 (off, the default) to 6 (trace) |
| `CLI_HTTP_PORT` | Local port for the interactive login, 8080 by default |

The CLI also reads a `.env` file in the folder where it runs.
