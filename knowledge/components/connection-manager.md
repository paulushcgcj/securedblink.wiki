---
type: Component
title: Connection Manager
description: Builds and caches SQLAlchemy engines from DB_* environment variables and credential-vault aliases.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/connections.py
tags: [sqlalchemy, connections, engine-cache]
timestamp: 2026-08-24T09:30:00Z
---

# Connection Manager

`securedblink.connections.ConnectionManager` builds and caches SQLAlchemy engines for every connection the agent can name. Lookups check the vault first, then `DB_<NAME>` environment variables.

# Schema

| Member | Purpose |
|---|---|
| `names()` / `vault_names()` / `all_names()` | Sorted names per source and union |
| `engine(name)` | Cached lookup; raises `ValueError` listing available names on miss |
| `get_engine_by_alias(alias)` | Explicit vault-only lookup |
| `is_vault_alias(name)` | Index membership check |

Environment parsing (`_load_urls`) lowercases the suffix after `DB_`, reserves `MAX_ROWS`, and runs once at construction. Two caches hold one engine per env name and one per vault alias for the process lifetime.

Vault credential application (`_get_vault_engine`) parses the stored URL with `make_url()` and applies separately stored `username`/`password` through `url.set()`. Stored parameters take precedence over URL-embedded credentials, which is what makes separate-argument registration work for Oracle thin URLs. See [Vault Store](/components/vault-store.md).

# Examples

Happy path:

```python
manager.engine("analytics")   # DB_ANALYTICS env var -> cached Engine
```

Edge case:

```python
manager.engine("reporting")
# ValueError: Connection 'reporting' not found.
#   Available env connections: 'analytics'
#   Available vault aliases: 'billing', 'erp'
```

Constraints: env URLs are captured at startup; a name in both sources resolves to the vault; revoked aliases keep already-built engines alive.

Change Impact: [MCP Server](/components/mcp-server.md) calls this from every connection tool.

# Citations

[1] securedblink/connections.py
