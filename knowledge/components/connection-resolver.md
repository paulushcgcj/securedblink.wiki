---
type: Component
title: Connection Resolver
description: Resolves connection configs from vault aliases with direct-URL fallback and source tagging.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/vault/resolver.py
tags: [vault, resolution]
timestamp: 2026-08-24T09:30:00Z
---

# Connection Resolver

`securedblink.vault.resolver.ConnectionResolver` answers "give me a connection config for this alias or URL". `resolve(alias=None, url=None)` prefers the vault, falls back to a direct URL, and tags results with `_source` (`vault` or `direct`) plus `_alias`. One instance serves the process through `get_resolver()`.

# Schema

| Member | Purpose |
|---|---|
| `resolve(alias?, url?)` | Vault first, URL fallback, `ValueError` when neither resolves |
| `resolve_alias(alias)` / `resolve_url(url)` | Single-source lookups |
| `get_all_vault_aliases()`, `get_vault_metadata(alias)`, `alias_exists(alias)` | Delegations to the [Vault Store](/components/vault-store.md) |

The [Connection Manager](/components/connection-manager.md) turns resolved configs into engines; the resolver stays the pure lookup layer. Direct-URL support exists for backward compatibility.

# Examples

```python
resolver.resolve(alias="analytics")
# -> {"jdbc_url": "...", "_source": "vault", "_alias": "analytics", ...}
resolver.resolve()
# -> ValueError: Either alias or url must be provided
```

Constraints: no environment-variable fallback here (unlike the manager's `engine()`); underscore-marked fields are conventions.

Change Impact: instantiated by [MCP Server](/components/mcp-server.md) at startup.

# Citations

[1] securedblink/vault/resolver.py
