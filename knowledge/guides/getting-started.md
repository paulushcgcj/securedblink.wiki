---
type: Guide
title: Getting Started
description: Install securedblink, wire it into an MCP client, register the first connection, and run the first gated write.
resource: https://github.com/paulushcgcj/securedblink#readme
tags: [mcp, setup, installation]
timestamp: 2026-08-24T09:30:00Z
---

# Getting Started

[securedblink](https://github.com/paulushcgcj/securedblink) is a local MCP server that sits between an LLM agent and your databases. Read-only SQL runs immediately. Every write is previewed, bound to a single-use token, and executed only after you approve it. Credentials live in your OS credential manager, never in chat history.

## 1. Install the command

```bash
# macOS / Linux standalone binary (PostgreSQL support only)
curl -fsSL https://raw.githubusercontent.com/paulushcgcj/securedblink/main/install.sh | bash

# All platforms via uv (required for Oracle, MySQL, SQL Server drivers)
uv tool install securedblink
uv tool install 'securedblink[oracle]'   # or [mysql], [mssql]
```

Windows uses `install.ps1` from PowerShell. Verify with `securedblink --version`.

## 2. Configure the MCP client

Connections are environment variables. The suffix after `DB_` becomes the connection name (`DB_ANALYTICS` → `analytics`).

| Variable | Default | Purpose |
|---|---|---|
| `DB_<NAME>` | — | SQLAlchemy URL for a named connection |
| `DB_MAX_ROWS` | 500 | Row cap for `query` results |
| `SECUREDBLINK_ALLOWED_ROOTS` | — | Directories allowed for vault file imports |

OpenCode (`opencode.jsonc`):

```json
{
  "mcp": {
    "securedblink": {
      "type": "local",
      "command": ["securedblink"],
      "environment": {
        "DB_LOCAL": "sqlite:///./local.db",
        "DB_MAX_ROWS": "500"
      }
    }
  }
}
```

Claude Desktop (`claude_desktop_config.json`) and VS Code Copilot (`.vscode/mcp.json`) use an equivalent `mcpServers`/`servers` block.

## 3. Register the first connection

Environment variables work everywhere; the vault keeps secrets out of config files:

```bash
securedblink register \
  --alias analytics \
  --jdbc-url "postgresql://db.example.com:5432/analytics" \
  --username app_user \
  --password "<secret>"
```

Aliases are lowercased; registering an existing alias fails unless `overwrite=true`. See [Register Examples](/guides/register-examples.md) for every driver.

## 4. Use it

1. `list_connections` — see what is configured.
2. `list_tables`, `describe_table` — explore schema.
3. `query(connection_name, sql)` — run read-only SQL, capped at `DB_MAX_ROWS`.
4. Writes go through the gated lane: `preview_mutation` returns a Markdown preview plus a single-use token (5 minute TTL); the agent shows it and asks; only after you say yes does it call `execute_mutation(connection_name, sql, confirmation_token)`. Altered SQL, wrong connection, expiry, or replay is rejected.

## Security model

| Guarantee | Mechanism |
|---|---|
| Reads free, writes gated | [SQL Classifier](/components/sql-classifier.md) routes safe statements to `query`; all else requires preview → token → approval |
| Human approval mandatory | [MCP Server](/components/mcp-server.md) validates exact SQL + connection + unexpired single-use token |
| Secrets never surface | [Vault Store](/components/vault-store.md) keeps values in the OS keyring; [Credential Redaction](/components/credential-redaction.md) scrubs logs and errors |
| File imports sandboxed | [Path Guard](/components/path-guard.md) enforces `SECUREDBLINK_ALLOWED_ROOTS` through symlink resolution |

# Examples

See the gated-write walkthrough in the wiki page [Getting Started](https://github.com/paulushcgcj/securedblink/wiki/Getting-Started).

# Citations

[1] [securedblink README](https://github.com/paulushcgcj/securedblink#readme)
[2] [Getting Started wiki page](https://github.com/paulushcgcj/securedblink/wiki/Getting-Started)
