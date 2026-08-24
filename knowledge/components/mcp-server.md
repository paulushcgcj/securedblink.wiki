---
type: Service
title: MCP Server
description: FastMCP server definition, ten registered tools, the confirmation-token store, and the CLI entry point.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/server.py
tags: [mcp, fastmcp, server, cli]
timestamp: 2026-08-24T09:30:00Z
---

# MCP Server

`securedblink.server` defines the FastMCP server and its ten tools. Every SQL statement is classified before execution: safe statements run through `query`, everything else must pass the preview → token → approval chain. The module also hosts the CLI entry point (`securedblink ...`) that starts the MCP server on stdio with no subcommand or manages the vault offline.

# Schema

## Tools

| Tool | Signature | Purpose |
|---|---|---|
| `list_connections` | `()` | Env-var connections plus vault aliases |
| `list_tables` | `(connection_name)` | Tables and views via SQLAlchemy inspector |
| `describe_table` | `(connection_name, table_name)` | Columns, PK, FKs, indexes |
| `query` | `(connection_name, sql)` | Read-only lane; rows capped by `DB_MAX_ROWS` |
| `preview_mutation` | `(connection_name, sql)` | Markdown preview plus single-use token |
| `execute_mutation` | `(connection_name, sql, confirmation_token)` | Executes only with a valid token |
| `vault_register_connection` | `(alias, jdbc_url, username?, password?, driver?, overwrite?)` | Keyring registration |
| `vault_register_from_path` | `(alias, file_path, overwrite?)` | Import from `.env`/`.properties`/YAML under allowed roots |
| `vault_list` | `()` | Alias metadata only |
| `vault_revoke` | `(alias)` | Idempotent delete |

## Confirmation-token store

`_PendingToken` holds connection, stripped SQL, and expiry; `_TOKEN_TTL = 300` seconds; expired entries are purged lazily on each preview/execute. `preview_mutation` issues `secrets.token_urlsafe(16)`. `execute_mutation` rejects missing/expired tokens, mismatched connections, or altered SQL, and consumes the token before executing inside `engine.begin()`, making replay impossible.

## CLI

```text
securedblink                          # starts the MCP server (blocking)
securedblink register --alias A --jdbc-url URL [--username U] [--password P] [--driver D] [--overwrite]
securedblink register-from-path --alias A --file-path PATH [--overwrite]
securedblink list
securedblink update [--apply]
```

All output goes to stderr through structlog (see [Logging](/components/logging.md)).

# Examples

Happy path, gated update:

```text
preview_mutation("analytics", "UPDATE accounts SET stale = true WHERE last_login < '2025-01-01'")
-> DATA MODIFICATION preview + token
execute_mutation("analytics", <same SQL>, <token>)
-> Executed successfully. 142 row(s) affected.
```

Edge case, tampered SQL:

```text
execute_mutation("analytics", "DELETE FROM orders", <token issued for a different statement>)
-> "SQL does not match what was previewed."
```

Startup verifies the keyring backend ([Vault Store](/components/vault-store.md)); an insecure backend logs a warning and defers failure to vault-tool calls.

Change Impact: [Getting Started](/guides/getting-started.md) and [Register Examples](/guides/register-examples.md) describe this surface from the user's side; [Connection Manager](/components/connection-manager.md) supplies engines.

# Citations

[1] securedblink/server.py
[2] [MCP Server wiki page](https://github.com/paulushcgcj/securedblink/wiki/MCP-Server)
