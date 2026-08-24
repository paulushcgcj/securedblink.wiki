---
type: Guide
title: Register Examples
description: Per-driver vault_register_connection examples and config-file imports for the securedblink credential vault.
resource: https://github.com/paulushcgcj/securedblink/wiki/Register-Examples
tags: [vault, registration, drivers]
timestamp: 2026-08-24T09:30:00Z
---

# Register Examples

Two registration paths exist:

- `vault_register_connection(alias, jdbc_url, username=None, password=None, driver=None, overwrite=False)`
- `vault_register_from_path(alias, file_path, overwrite=False)`

Universal behavior: aliases are lowercased; duplicates require `overwrite=true`; stored credentials live in the OS keyring as JSON while `~/.securedblink/aliases.json` holds metadata only; secrets never appear in responses, logs, or errors. Stored `username`/`password` are applied onto the parsed URL at connect time and take precedence over credentials embedded in `jdbc_url`.

## Driver requirements

| Driver | Install |
|---|---|
| PostgreSQL | Included (bundled) |
| SQLite | Built in |
| Oracle | `uv tool install 'securedblink[oracle]'` |
| MySQL | `uv tool install 'securedblink[mysql]'` |
| SQL Server | `uv tool install 'securedblink[mssql]'` |
| YAML imports | `uv tool install 'securedblink[yaml]'` |

## PostgreSQL

URL scheme: `postgresql://user:pass@host:5432/db`

```text
# URL-embedded
vault_register_connection(alias="analytics", jdbc_url="postgresql://app_user:s3cret@db.example.com:5432/analytics")

# Separate credentials (recommended)
vault_register_connection(
  alias="analytics",
  jdbc_url="postgresql://db.example.com:5432/analytics",
  username="app_user", password="s3cret"
)

# Replace an existing alias
vault_register_connection(..., overwrite=true)
```

CLI equivalent: `securedblink register --alias analytics --jdbc-url ... --username ... --password ...`.

## SQLite

No server, no credentials. Only the URL form applies:

```text
vault_register_connection(alias="local", jdbc_url="sqlite:///./data/local.db")
```

Relative paths resolve against the MCP server process working directory.

## Oracle

Extra `[oracle]`. URL scheme: `oracle+oracledb://user:pass@host:1521/service`. Thin URLs rarely carry passwords, so the separate-parameter form is the practical default:

```text
vault_register_connection(
  alias="warehouse",
  jdbc_url="oracle+oracledb://oracle.example.com:1521/ORCLPDB1",
  username="app_user", password="s3cret",
  driver="oracledb", overwrite=true
)
```

## MySQL

Extra `[mysql]`. URL scheme: `mysql+pymysql://user:pass@host:3306/db`.

```text
vault_register_connection(
  alias="billing",
  jdbc_url="mysql+pymysql://mysql.example.com:3306/billing",
  username="app_user", password="s3cret"
)
```

## SQL Server

Extra `[mssql]`. URL scheme: `mssql+pyodbc://user:pass@host/db?driver=...`; the ODBC driver name goes in the query string and the Microsoft ODBC driver must be installed on the host.

```text
vault_register_connection(
  alias="erp",
  jdbc_url="mssql+pyodbc://mssql.example.com/ERP?driver=ODBC+Driver+18+for+SQL+Server&TrustServerCertificate=yes",
  username="app_user", password="s3cret"
)
```

## Config-file imports

`vault_register_from_path` requires the file to sit under a colon-separated `SECUREDBLINK_ALLOWED_ROOTS` directory; symlinks are resolved before containment is checked (see [Path Guard](/components/path-guard.md)).

| Format | URL keys | Credential keys |
|---|---|---|
| `.env` | `DB_URL`, `DB_JDBC_URL`, `DATABASE_URL`, `JDBC_URL` | `DB_USERNAME`, `DB_PASSWORD` |
| `.properties` | `spring.datasource.url`, `datasource.url`, `database.url`, `db.url`, `jdbc.url`, `url` | same family for username/password/driver |
| `.yml` / `.yaml` (`[yaml]` extra) | Spring Boot `spring.datasource.*`, top-level `database:`/`datasource:`/`db:` maps, or flat keys | sibling fields |

```bash
export SECUREDBLINK_ALLOWED_ROOTS="$HOME/configs:/srv/app/config"
```

```yaml
spring:
  datasource:
    url: jdbc:postgresql://db.example.com:5432/analytics
    username: app_user
    password: s3cret
```

```text
vault_register_from_path(alias="analytics", file_path="/Users/me/configs/application.yml")
```

Common failures: unset allow-list variable, path outside every root (including through symlinks), no recognized URL key in the parsed file, unsupported extension, or a missing `pyyaml` install for YAML files. See [Config Parsers](/components/config-parsers.md) for full key-matching rules.

# Examples

List and revoke:

```text
vault_list()
{"aliases": [{"name": "analytics", "created_at": "...", "source": "direct"}]}

vault_revoke(alias="analytics")
{"alias": "analytics", "status": "revoked", "existed": true}
```

# Citations

[1] [Register Examples wiki page](https://github.com/paulushcgcj/securedblink/wiki/Register-Examples)
[2] [securedblink README — credential vault](https://github.com/paulushcgcj/securedblink#credential-vault)
