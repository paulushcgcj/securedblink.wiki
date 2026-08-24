# Connection Manager

> **Type:** Component
> **Source:** `securedblink/connections.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

Builds and caches SQLAlchemy engines for every connection the agent can name. Two sources feed it: `DB_<NAME>` environment variables parsed at startup, and credential-vault aliases resolved on demand. Lookups check the vault first, then environment variables.

## Public interface

| Member | Purpose |
|---|---|
| `ConnectionManager()` | Loads `DB_*` URLs once and initializes the two engine caches |
| `names()` | Sorted env-var connection names |
| `vault_names()` | Sorted vault alias names |
| `all_names()` | Sorted union of both sources |
| `engine(name)` | Cached engine lookup; vault first, then env; raises `ValueError` with available names when nothing matches |
| `get_engine_by_alias(alias)` | Explicit vault-only lookup |
| `is_vault_alias(name)` | True when the name is a registered alias |

## Environment parsing

`_load_urls()` scans `os.environ` for keys starting with `DB_`. The suffix is lowercased into the connection name (`DB_ANALYTICS` becomes `analytics`). `DB_MAX_ROWS` sits in the reserved set and is never treated as a connection. Parsing happens once, in the constructor; variables exported after the server starts are invisible until restart.

## Engine caching

Two independent caches:

| Cache | Key | Filled by |
|---|---|---|
| `_engines` | Lowercased env name | `create_engine(url)` from the parsed env URL |
| `_vault_engines` | Lowercased alias | `_get_vault_engine`, described below |

A repeated `engine("analytics")` call returns the same object; one engine per connection per process.

## Vault credential application

`_get_vault_engine(alias)` reads the stored config from the [Vault Store](Vault-Store), then:

1. Raises `ValueError` when the alias or its `jdbc_url` is missing.
2. Parses the URL with SQLAlchemy's `make_url()`.
3. Applies stored `username` and `password` with `url.set()` when present.

Stored parameters take precedence over credentials embedded in the URL. This is why registering with separate `username=` and `password=` arguments works reliably even for URLs that carry no credentials, such as Oracle thin URLs.

## Known constraints

- Env URLs are captured at construction; runtime `export` has no effect until the server restarts.
- A name present in both sources resolves to the vault alias, because vault lookups run first.
- Engines hold connection pools; nothing disposes them before process exit.
- Revoking an alias mid-session removes it from the vault but does not dispose an engine already built from it.

## Examples

Happy path, environment variable:

```text
DB_ANALYTICS=postgresql://user:pass@host:5432/analytics
manager.engine("analytics")  # -> cached Engine for that URL
```

Edge case, unknown name:

```text
manager.engine("reporting")
-> ValueError: Connection 'reporting' not found.
   Available env connections: 'analytics'
   Available vault aliases: 'billing', 'erp'
```

## Dependencies

**Depends on:** [Vault Store](Vault-Store); external: `sqlalchemy.create_engine`, `sqlalchemy.engine.make_url`.

**Depended on by:** [MCP Server](MCP-Server), which calls `engine()`, `names()`, and `vault_names()` from every connection tool.

## Change Impact

Pages referencing this module: [Getting Started](Getting-Started), [MCP Server](MCP-Server).

## See also

[Vault Store](Vault-Store) · [MCP Server](MCP-Server)
