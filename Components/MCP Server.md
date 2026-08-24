# MCP Server

> **Type:** Service
> **Source:** `securedblink/server.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

The FastMCP server definition and the ten registered tools. Every SQL statement entering the server is classified first: safe statements run through `query`, everything else must pass the preview → token → approval chain. The module also hosts the CLI entry point (`securedblink ...`) that either starts the MCP server on stdio or manages the vault offline.

## Public Interface

### MCP tools

| Tool | Signature | Purpose |
|---|---|---|
| `list_connections` | `()` | Lists env-var connections and vault aliases |
| `list_tables` | `(connection_name)` | Tables and views via SQLAlchemy inspector |
| `describe_table` | `(connection_name, table_name)` | Columns, PK, FKs, indexes |
| `query` | `(connection_name, sql)` | Read-only lane; rows capped by `DB_MAX_ROWS` (default 500) |
| `preview_mutation` | `(connection_name, sql)` | Markdown preview + single-use confirmation token |
| `execute_mutation` | `(connection_name, sql, confirmation_token)` | Executes only with a valid token |
| `vault_register_connection` | `(alias, jdbc_url, username?, password?, driver?, overwrite?)` | Stores credentials in the keyring |
| `vault_register_from_path` | `(alias, file_path, overwrite?)` | Imports from `.env`/`.properties`/YAML under allowed roots |
| `vault_list` | `()` | Alias metadata only — no secrets |
| `vault_revoke` | `(alias)` | Idempotent delete |

### CLI (`cli_main`, the `[project.scripts]` entry point)

```text
securedblink                        # no subcommand → starts the MCP server (blocking)
securedblink --version
securedblink register --alias A --jdbc-url URL [--username U] [--password P] [--driver D] [--overwrite]
securedblink register-from-path --alias A --file-path PATH [--overwrite]
securedblink list
securedblink update [--apply]
```

All CLI output goes to stderr through structlog; stdout is reserved for the MCP stdio protocol.

## Confirmation-token store

- `_PendingToken` holds `connection`, `sql` (stripped), and `expires_at`.
- `_TOKEN_TTL = 300` seconds. Tokens are purged lazily on each preview/execute.
- `preview_mutation` issues `secrets.token_urlsafe(16)`.
- `execute_mutation` rejects when the token is missing/expired, the connection name differs, or the SQL string differs from what was previewed. On success the token is consumed before execution — replay is impossible within a process lifetime.

The badge in the preview reflects severity: `DATA MODIFICATION`, `DESTRUCTIVE -- POTENTIAL DATA LOSS`, or `UNCLASSIFIED QUERY (treated as mutation)` for unknown statements.

## Internal structure

- Module-level singletons: `_db = ConnectionManager()`, `_vault = get_vault_store()`, `_resolver = get_resolver()` (see [Connection Resolver](Connection-Resolver)).
- Startup calls `verify_secure_backend()`; an `InsecureKeyringError` logs a warning but does not stop the server — vault tools fail later if called.
- `_fmt_table` renders result rows as Markdown, escaping pipes and newlines; NULL renders as the literal string.
- `_notify_update` prints a non-blocking update notice before CLI subcommands (skipped for `update` itself).
- The FastMCP `instructions` field embeds the agent-facing contract: reads go straight to `query`; writes require showing the preview and asking the user.

## Dependencies

**Depends on:** [Connection Manager](Connection-Manager), [SQL Classifier](SQL-Classifier), [Vault Store](Vault-Store), [Connection Resolver](Connection-Resolver), [Config Parsers](Config-Parsers), [Path Guard](Path-Guard), [Credential Redaction](Credential-Redaction), [Logging](Logging), [Update Check](Update-Check); external: `mcp.server.fastmcp.FastMCP`, `sqlalchemy`.

**Depended on by:** the installed `securedblink` console script; MCP clients launch this module as a subprocess.

## Known constraints

- Tokens live in process memory. Restarting the server invalidates outstanding tokens.
- `DB_MAX_ROWS` is read once at import time.
- Vault registration error logs record only the exception class name plus alias — never `str(e)`, which could embed URL credentials.
- `execute_mutation` runs inside `engine.begin()`; a failure rolls back automatically.

## Examples

Happy path — gated update:

```text
preview_mutation("analytics", "UPDATE accounts SET stale = true WHERE last_login < '2025-01-01'")
→ **DATA MODIFICATION** ... Confirmation token: `Ab3dE...`
execute_mutation("analytics", same SQL, "Ab3dE...")
→ Executed successfully. 142 row(s) affected.
```

Edge case — tampered SQL rejected:

```text
preview_mutation("analytics", "DELETE FROM orders WHERE id = 7")
execute_mutation("analytics", "DELETE FROM orders", <token>)
→ "SQL does not match what was previewed."
```

## Change Impact

Pages referencing this module: [Getting Started](Getting-Started), [Register Examples](Register-Examples), Home navigation.

## See also

[Connection Manager](Connection-Manager) · [SQL Classifier](SQL-Classifier) · [Vault Store](Vault-Store) · [Connection Resolver](Connection-Resolver)
