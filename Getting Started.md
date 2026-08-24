# Getting Started

> **Audience:** engineers wiring securedblink into an MCP client for the first time
> **Last updated:** 2026-08-24
> **Status:** Current

[securedblink](https://github.com/paulushcgcj/securedblink) is a local MCP server that sits between an LLM agent and your databases. Read-only SQL runs immediately. Every write is previewed, bound to a single-use token, and executed only after you approve it. Credentials live in your OS credential manager, never in chat history.

This guide covers four steps: install the command, configure the MCP client, register a database connection, and run your first queries.

## 1. Install the command

Pick one distribution.

**macOS / Linux — standalone binary (recommended):**

```bash
curl -fsSL https://raw.githubusercontent.com/paulushcgcj/securedblink/main/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/paulushcgcj/securedblink/main/install.ps1 | iex
```

**PyPI / uv — all platforms:**

```bash
uv tool install securedblink
```

Standalone installers bundle PostgreSQL support only. Install via `uv tool` when you need Oracle, MySQL, or SQL Server drivers:

```bash
uv tool install 'securedblink[oracle]'
uv tool install 'securedblink[mysql]'
uv tool install 'securedblink[mssql]'
```

See [Register Examples](Register-Examples) for the driver-to-extra mapping.

Verify the installation:

```bash
securedblink --version
```

## 2. Configure the MCP client

The `securedblink` command must be on the MCP client's `PATH`. If it is not, use its absolute path (for example `/usr/local/bin/securedblink`) in the config.

Connections are declared as environment variables. The suffix after `DB_` becomes the connection name the agent sees (`DB_ANALYTICS` → `analytics`). Two variables control behavior:

| Variable | Default | Purpose |
|---|---|---|
| `DB_<NAME>` | — | SQLAlchemy URL for a named connection |
| `DB_MAX_ROWS` | `500` | Row cap for `query` results |
| `SECUREDBLINK_ALLOWED_ROOTS` | — | Directories allowed for vault file imports |

### OpenCode

Add to `~/.config/opencode/opencode.jsonc` or `.opencode.json` in a project:

```json
{
  "mcp": {
    "securedblink": {
      "type": "local",
      "command": ["securedblink"],
      "environment": {
        "DB_ANALYTICS": "postgresql://user:password@host:5432/analytics",
        "DB_LOCAL": "sqlite:///./local.db",
        "DB_MAX_ROWS": "500"
      }
    }
  }
}
```

### VS Code Copilot

Add to `.vscode/mcp.json` or `~/.vscode/mcp.json`:

```json
{
  "servers": {
    "securedblink": {
      "type": "stdio",
      "command": "securedblink",
      "env": {
        "DB_ANALYTICS": "postgresql://user:password@host:5432/analytics",
        "DB_LOCAL": "sqlite:///./local.db",
        "DB_MAX_ROWS": "500"
      }
    }
  }
}
```

### Claude Desktop

Add to `claude_desktop_config.json` (Settings → Developer → Edit Config):

```json
{
  "mcpServers": {
    "securedblink": {
      "command": "securedblink",
      "env": {
        "DB_LOCAL": "sqlite:///./local.db",
        "DB_MAX_ROWS": "500"
      }
    }
  }
}
```

Restart the client after editing. Avoid committing real credentials to these files — prefer the vault for secrets.

## 3. Register the first database connection

You have two options. Environment variables work everywhere; the vault keeps secrets out of config files and shell history.

### Option A — environment variable

Set the variable before starting the MCP server:

```bash
export DB_LOCAL=sqlite:///./local.db
export DB_ANALYTICS=postgresql://user:password@db.example.com:5432/analytics
```

### Option B — credential vault

The vault stores connection credentials in the system credential manager: macOS Keychain, Windows Credential Manager, or Linux Secret Service (gnome-keyring). The agent sees only an alias.

From the terminal:

```bash
securedblink register \
  --alias analytics \
  --jdbc-url "postgresql://db.example.com:5432/analytics" \
  --username app_user \
  --password "<secret>"
```

Or from inside the chat session, ask the agent to call the `vault_register_connection` tool with the same parameters (`alias`, `jdbc_url`, optional `username`, `password`, `driver`, `overwrite`).

Aliases are lowercased. Registering an existing alias fails unless you pass `overwrite=true`.

List what is registered:

```bash
securedblink list
```

The index at `~/.securedblink/aliases.json` holds alias names and metadata only — no secrets. See [Register Examples](Register-Examples) for every driver and for importing from `.env`, `.properties`, or YAML files with `vault_register_from_path`.

## 4. Use it

Once the client connects, the agent discovers ten tools. The typical exploration flow:

1. `list_connections` — see what is configured.
2. `list_tables(connection_name)` — list tables and views.
3. `describe_table(connection_name, table_name)` — columns, keys, indexes.
4. `query(connection_name, sql)` — run read-only SQL.

### Read lane

`SELECT`, `EXPLAIN`, `SHOW`, `DESCRIBE`, `DESC`, `PRAGMA`, and safe `WITH` queries execute immediately:

```sql
SELECT count(*) FROM orders WHERE created_at > now() - interval '7 days';
```

Results are capped at `DB_MAX_ROWS` rows (default 500). A capped result tells you to add `LIMIT`.

### Gated write lane

Everything else goes through preview, approval, execution:

1. The agent calls `preview_mutation(connection_name, sql)`. The server classifies the statement (`mutation` or `destructive`), returns a Markdown preview of the exact SQL, and issues a confirmation token.
2. The agent shows you the preview and asks: *"Do you confirm running this update query on `analytics`?"*
3. You answer yes — or no, and nothing runs.
4. On yes, the agent calls `execute_mutation(connection_name, sql, confirmation_token)`.

The token is single-use, expires after five minutes, and binds the exact SQL string and connection name. Altered SQL, a different connection, an expired token, or a replay attempt is rejected. The server consumes the token on successful execution.

Example session:

```text
Agent: I'll update the stale flag on inactive accounts.
       [calls preview_mutation("analytics", "UPDATE accounts SET stale = true WHERE last_login < '2025-01-01'")]
Server: **DATA MODIFICATION**
        UPDATE accounts SET stale = true WHERE last_login < '2025-01-01'
        Confirmation token: `Ab3dE...` (expires in 5 minutes, single-use)
Agent: Do you confirm running this update query on `analytics`?
You:   Yes.
Agent: [calls execute_mutation with the token]
Server: Executed successfully. 142 row(s) affected.
```

## Security model

| Guarantee | How it works |
|---|---|
| Reads are free, writes are gated | `classify()` routes safe statements to `query`; all others require the preview → token → approval chain ([SQL Classifier](SQL-Classifier)) |
| Human approval is mandatory | `execute_mutation` refuses to run without a valid, unexpired, single-use token that matches the exact SQL and connection ([MCP Server](MCP-Server)) |
| Secrets never surface | Vault values stay in the OS keyring; responses, logs, and error messages are redacted ([Vault Store](Vault-Store), [Credential Redaction](Credential-Redaction)) |
| File imports are sandboxed | `vault_register_from_path` only reads paths under `SECUREDBLINK_ALLOWED_ROOTS`, resolved through symlinks ([Path Guard](Path-Guard)) |
| No plaintext fallback | If no secure keyring backend exists, vault tools refuse to store credentials; use `DB_*` env vars instead |

If no secure backend is available (headless Linux without gnome-keyring), the server starts but vault tools fail when called. Use environment variables there.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `No connections configured` | No `DB_*` vars set and no vault aliases registered. Set one or register one. |
| `Connection 'x' not found` lists available names | Name mismatch. Names are the lowercased `DB_` suffix or the vault alias. |
| Vault registration fails on Linux | No Secret Service daemon running. Install gnome-keyring and libsecret, or fall back to env vars. |
| `Path ... is not within an allow-listed root` | Add the file's parent directory to `SECUREDBLINK_ALLOWED_ROOTS`. |

## Next steps

- [Register Examples](Register-Examples) — per-driver registration snippets and config-file imports.
- [MCP Server](MCP-Server) — the full tool surface.
- [Architecture notes in Home](Home) — how the pieces fit together.

## Source references

- README.md — installation and client configuration
- securedblink/server.py — tool definitions and CLI entry point
