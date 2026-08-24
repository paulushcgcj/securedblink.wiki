---
type: Component
title: Config Parsers
description: Extracts connection details from .env, .properties, and .yml/.yaml files into a ConnectionConfig.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/vault/parsers.py
tags: [parsing, env, properties, yaml]
timestamp: 2026-08-24T09:30:00Z
---

# Config Parsers

`securedblink.vault.parsers.parse_config_file(path)` dispatches on extension and returns a `ConnectionConfig` (`jdbc_url`, `username`, `password`, `driver`, `source_format`). `is_valid()` requires a non-empty URL; `to_dict()` produces the shape the [Vault Store](/components/vault-store.md) persists.

# Schema

| Format | URL keys | Notes |
|---|---|---|
| `.env` | `DB_URL`, `DB_JDBC_URL`, `DATABASE_URL`, `JDBC_URL` | Case-insensitive; `DB_USERNAME`/`DB_PASSWORD`; quotes stripped |
| `.properties` | `spring.datasource.url`, `datasource.url`, `database.url`, `db.url`, `jdbc.url`, `url`, `jdbcurl` | ISO-8859-1; `#`/`!` comments; first `=` or `:` splits; keys lowercased and matched by substring, first line wins per field |
| `.yml` / `.yaml` | Spring Boot `spring.datasource.*`, top-level `database:`/`datasource:`/`db:` maps, flat top-level keys | Requires the `[yaml]` extra; `ImportError` with install hint when missing |

Unknown extensions raise `ValueError`; missing files raise `FileNotFoundError`.

# Examples

```python
config = parse_config_file("/srv/app/application.properties")
config.is_valid()       # True when a URL key matched
parse_config_file("/srv/app/config.toml")
# -> ValueError: Unsupported configuration file format: .toml.
```

Constraints: substring matching can over-match unusual keys (any key containing a fragment); only the first connection per file is extracted; `${...}` interpolation is not performed.

Change Impact: called by [Path Guard](/components/path-guard.md)-cleared paths inside `vault_register_from_path` ([MCP Server](/components/mcp-server.md)).

# Citations

[1] securedblink/vault/parsers.py
