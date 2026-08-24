# Register Examples

> **Audience:** engineers registering database connections in the securedblink credential vault
> **Last updated:** 2026-08-24
> **Status:** Current

Every example below calls the real tool signatures. Two registration paths exist:

- `vault_register_connection(alias, jdbc_url, username=None, password=None, driver=None, overwrite=False)` — direct registration.
- `vault_register_from_path(alias, file_path, overwrite=False)` — import from a `.env`, `.properties`, or `.yml`/`.yaml` file.

The same registrations work from the terminal with the CLI: `securedblink register --alias ... --jdbc-url ...` and `securedblink register-from-path --alias ... --file-path ...`.

Behavior that applies to every driver:

- Aliases are lowercased. `Analytics` and `analytics` are the same alias.
- Registering an existing alias fails with a `VaultStoreError` unless `overwrite=true`.
- Credentials are stored in the OS keyring as JSON (`jdbc_url`, optional `username`, `password`, `driver`). The index at `~/.securedblink/aliases.json` stores metadata only.
- When connecting, stored `username`/`password` values are applied onto the parsed URL and take precedence over credentials embedded in `jdbc_url`. Passing separate parameters is fully supported and is the recommended form.
- Secrets never appear in responses, logs, or error messages.

## Driver requirements

Standalone installers bundle PostgreSQL support only. Extra drivers come from PyPI extras:

| Driver | Install command |
|---|---|
| PostgreSQL | Included (bundled) |
| SQLite | Built in |
| Oracle | `uv tool install 'securedblink[oracle]'` |
| MySQL | `uv tool install 'securedblink[mysql]'` |
| SQL Server | `uv tool install 'securedblink[mssql]'` |
| YAML import support | `uv tool install 'securedblink[yaml]'` |

The YAML extra is only needed for `vault_register_from_path` with `.yml`/`.yaml` files (PyYAML).

---

## PostgreSQL

URL scheme: `postgresql://user:pass@host:5432/db`

**Credentials embedded in the URL:**

```text
vault_register_connection(
  alias="analytics",
  jdbc_url="postgresql://app_user:s3cret@db.example.com:5432/analytics"
)
```

**Separate username and password (recommended):**

```text
vault_register_connection(
  alias="analytics",
  jdbc_url="postgresql://db.example.com:5432/analytics",
  username="app_user",
  password="s3cret"
)
```

**CLI equivalent:**

```bash
securedblink register \
  --alias analytics \
  --jdbc-url "postgresql://db.example.com:5432/analytics" \
  --username app_user \
  --password "<secret>"
```

**Replace an existing alias:**

```text
vault_register_connection(
  alias="analytics",
  jdbc_url="postgresql://db.example.com:5432/analytics",
  username="app_user",
  password="new-secret",
  overwrite=true
)
```

---

## SQLite

URL scheme: `sqlite:///./path/to/file.db`

SQLite has no server and no credentials. Only the URL-embedded form applies:

```text
vault_register_connection(
  alias="local",
  jdbc_url="sqlite:///./data/local.db"
)
```

There is nothing to pass for `username` or `password`; omit both. A relative path resolves against the working directory of the MCP server process.

---

## Oracle

Requires the `oracle` extra: `uv tool install 'securedblink[oracle]'`.

URL scheme: `oracle+oracledb://user:pass@host:1521/service`

**Credentials embedded in the URL:**

```text
vault_register_connection(
  alias="warehouse",
  jdbc_url="oracle+oracledb://app_user:s3cret@oracle.example.com:1521/ORCLPDB1"
)
```

**Separate username and password (recommended):**

```text
vault_register_connection(
  alias="warehouse",
  jdbc_url="oracle+oracledb://oracle.example.com:1521/ORCLPDB1",
  username="app_user",
  password="s3cret"
)
```

The separate form is especially useful for Oracle thin URLs, which rarely carry passwords in practice.

**With the optional driver parameter:**

```text
vault_register_connection(
  alias="warehouse",
  jdbc_url="oracle+oracledb://oracle.example.com:1521/ORCLPDB1",
  username="app_user",
  password="s3cret",
  driver="oracledb",
  overwrite=true
)
```

---

## MySQL

Requires the `mysql` extra: `uv tool install 'securedblink[mysql]'`.

URL scheme: `mysql+pymysql://user:pass@host:3306/db`

**Credentials embedded in the URL:**

```text
vault_register_connection(
  alias="billing",
  jdbc_url="mysql+pymysql://app_user:s3cret@mysql.example.com:3306/billing"
)
```

**Separate username and password (recommended):**

```text
vault_register_connection(
  alias="billing",
  jdbc_url="mysql+pymysql://mysql.example.com:3306/billing",
  username="app_user",
  password="s3cret"
)
```

**CLI equivalent with overwrite:**

```bash
securedblink register \
  --alias billing \
  --jdbc-url "mysql+pymysql://mysql.example.com:3306/billing" \
  --username app_user \
  --password "<secret>" \
  --overwrite
```

---

## SQL Server

Requires the `mssql` extra: `uv tool install 'securedblink[mssql]'`.

URL scheme: `mssql+pyodbc://user:pass@host/db?driver=...` — the ODBC driver name goes in the query string.

**Credentials embedded in the URL:**

```text
vault_register_connection(
  alias="erp",
  jdbc_url="mssql+pyodbc://app_user:s3cret@mssql.example.com/ERP?driver=ODBC+Driver+18+for+SQL+Server"
)
```

**Separate username and password (recommended):**

```text
vault_register_connection(
  alias="erp",
  jdbc_url="mssql+pyodbc://mssql.example.com/ERP?driver=ODBC+Driver+18+for+SQL+Server&TrustServerCertificate=yes",
  username="app_user",
  password="s3cret"
)
```

The ODBC driver itself must be installed on the host (for example Microsoft ODBC 18) — the Python `pyodbc` package wraps it.

---

## Import from config files

`vault_register_from_path` reads a connection from a file. The path must exist under one of the directories listed in `SECUREDBLINK_ALLOWED_ROOTS` (colon-separated). Symlinks are resolved before the check, so a link pointing outside the roots is rejected.

```bash
export SECUREDBLINK_ALLOWED_ROOTS="$HOME/configs:/srv/app/config"
```

Without this variable, every path-based registration fails.

### .env files

Recognized keys: `DB_URL`, `DB_JDBC_URL`, `DATABASE_URL`, or `JDBC_URL` for the URL; `DB_USERNAME` and `DB_PASSWORD` for credentials.

```ini
# ~/configs/analytics.env
DB_URL=postgresql://db.example.com:5432/analytics
DB_USERNAME=app_user
DB_PASSWORD=s3cret
```

```text
vault_register_from_path(
  alias="analytics",
  file_path="/Users/me/configs/analytics.env"
)
```

### .properties files

Recognized keys: `jdbc.url`, `spring.datasource.url`, `datasource.url`, `database.url`, or `db.url` (same family for username/password/driver). Both `=` and `:` separators work; `#` and `!` start comments.

```properties
# /srv/app/config/application.properties
spring.datasource.url=jdbc:postgresql://db.example.com:5432/analytics
spring.datasource.username=app_user
spring.datasource.password=s3cret
spring.datasource.driver-class-name=org.postgresql.Driver
```

```text
vault_register_from_path(
  alias="analytics",
  file_path="/srv/app/config/application.properties",
  overwrite=true
)
```

The `driver-class-name` value lands in the vault's `driver` field.

### .yml / .yaml files

Requires the `yaml` extra. Recognized shapes: Spring Boot `spring.datasource.*`, top-level `database:`/`datasource:`/`db:` maps, or flat `url`/`username`/`password` keys.

```yaml
# ~/configs/application.yml
spring:
  datasource:
    url: jdbc:postgresql://db.example.com:5432/analytics
    username: app_user
    password: s3cret
    driver-class-name: org.postgresql.Driver
```

```text
vault_register_from_path(
  alias="analytics",
  file_path="/Users/me/configs/application.yml"
)
```

### Failure cases

| Symptom | Cause |
|---|---|
| `SECUREDBLINK_ALLOWED_ROOTS ... not configured` error | Set the variable to include the file's parent directory. |
| `Path ... is not within an allow-listed root` | Path escapes all roots, including through symlinks. Add the real parent directory. |
| `Could not extract valid connection URL` | File parsed but none of the recognized URL keys matched. Check key names against the lists above. |
| `Unsupported configuration file format` | Extension must be `.env`, `.properties`, `.yml`, or `.yaml`. |
| PyYAML ImportError on `.yml` | Install the `yaml` extra: `uv tool install 'securedblink[yaml]'`. |

## Managing aliases

```text
vault_list()
{"aliases": [{"name": "analytics", "created_at": "...", "source": "direct"}]}
```

`source` is `"direct"` for `vault_register_connection` and `"path"` for `vault_register_from_path`.

Revoke (idempotent — succeeds even if the alias does not exist):

```text
vault_revoke(alias="analytics")
{"alias": "analytics", "status": "revoked", "existed": true}
```

Terminal equivalents:

```bash
securedblink list
securedblink register --alias analytics --jdbc-url "..."   # re-register instead of revoke+add
```

## See also

- [Getting Started](Getting-Started) — first-time setup flow.
- [Vault Store](Vault-Store) — storage format and backend verification.
- [Config Parsers](Config-Parsers) — full key-matching rules per format.
- [Path Guard](Path-Guard) — allow-list validation details.
