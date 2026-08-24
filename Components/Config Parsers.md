# Config Parsers

> **Type:** Component
> **Source:** `securedblink/vault/parsers.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

Turns `.env`, `.properties`, and `.yml`/`.yaml` files into a `ConnectionConfig`. `parse_config_file(path)` dispatches on extension; `is_valid()` then decides whether a usable URL was found. `vault_register_from_path` and the `register-from-path` CLI subcommand both call it after the [Path Guard](Path-Guard) clears the location.

## ConnectionConfig

Fields: `jdbc_url`, `username`, `password`, `driver`, `source_format`. `to_dict()` drops unset fields, producing exactly the shape the [Vault Store](Vault-Store) persists. `is_valid()` requires a non-empty `jdbc_url`.

## Format rules

### .env

Line-oriented, case-insensitive, `#` comments. URL keys, tried per line: `DB_URL`, `DB_JDBC_URL`, `DATABASE_URL`, `JDBC_URL`. Credentials: `DB_USERNAME`, `DB_PASSWORD`. Surrounding quotes are stripped from values.

### .properties

Read as ISO-8859-1 per the Java properties spec. `#` and `!` start comments; lines split on the first `=` or `:`. Keys are lowercased, then matched by substring membership against these fragments (first matching line wins each field):

| Field | Matching key fragments |
|---|---|
| URL | `spring.datasource.url`, `datasource.url`, `database.url`, `db.url`, `jdbc.url`, `url`, `jdbcurl` |
| Username | `spring.datasource.username`, `datasource.username`, `database.username`, `db.username`, `jdbc.username`, `username`, `user`, `jdbcuser` |
| Password | `spring.datasource.password`, `datasource.password`, `database.password`, `db.password`, `jdbc.password`, `password`, `passwd`, `pwd`, `jdbcpassword` |
| Driver | `spring.datasource.driver-class-name`, `datasource.driver`, `database.driver`, `db.driver`, `jdbc.driver`, `driver` |

### .yml / .yaml

Requires the `[yaml]` extra (`pyyaml`); parsing without it raises `ImportError` with an install hint. Three shapes, tried in order:

1. Spring Boot: `spring.datasource.*`, accepting `url`/`jdbc-url`/`jdbcUrl`, `username`/`user`, `password`/`passwd`, and `driver-class-name`/`driverClassName`.
2. Top-level maps: `database:`, `datasource:`, or `db:` with `url`, `username`, `password`, `driver`.
3. Flat top-level keys: `url`/`jdbc_url`/`database_url` plus sibling fields.

## Dispatch

| Extension | Parser | Missing dependency |
|---|---|---|
| `.env` | Line scanner | None |
| `.properties` | Line scanner | None |
| `.yml`, `.yaml` | `yaml.safe_load` | Install the `[yaml]` extra |

Unknown extensions raise `ValueError`; missing files raise `FileNotFoundError`.

## Known constraints

- Substring key matching is generous: any `.properties` key containing a fragment can supply a value if no closer match appeared earlier in the file.
- Only the first connection in a file is extracted.
- Values are taken literally; `${...}` variable interpolation is not performed.

## Examples

Happy path, Spring Boot properties:

```properties
spring.datasource.url=jdbc:postgresql://db.example.com:5432/analytics
spring.datasource.username=app_user
spring.datasource.password=s3cret
```

```python
config = parse_config_file("/srv/app/application.properties")
config.is_valid()      # True
config.source_format   # ".properties"
```

Edge case, unsupported extension:

```python
parse_config_file("/srv/app/config.toml")
# -> ValueError: Unsupported configuration file format: .toml.
#    Supported formats: .env, .properties, .yml, .yaml
```

## Dependencies

**Depends on:** [Connection Resolver](Connection-Resolver) consumes its output indirectly through the server; optional external `pyyaml`.

**Depended on by:** [MCP Server](MCP-Server) (`vault_register_from_path`, CLI `register-from-path`).

## Change Impact

Pages referencing this module: [Register Examples](Register-Examples), [MCP Server](MCP-Server).

## See also

[Vault Store](Vault-Store) · [Path Guard](Path-Guard)
