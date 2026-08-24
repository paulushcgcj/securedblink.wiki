# Connection Resolver

> **Type:** Component
> **Source:** `securedblink/vault/resolver.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

A small abstraction answering "give me a connection config for this alias or URL". `resolve()` prefers the vault, falls back to treating the argument as a direct URL, and tags the result with `_source` (`vault` or `direct`) plus `_alias` when applicable. One instance serves the process through `get_resolver()`.

## Public interface

| Member | Purpose |
|---|---|
| `resolve(alias=None, url=None)` | Vault lookup first, direct-URL fallback, `ValueError` when neither resolves |
| `resolve_alias(alias)` | Vault-only lookup |
| `resolve_url(url)` | Wraps a raw URL as a direct config |
| `get_all_vault_aliases()`, `get_vault_metadata(alias)`, `alias_exists(alias)` | Thin delegations to the [Vault Store](Vault-Store) |

Returned configs carry the stored `jdbc_url`/`username`/`password`/`driver` fields plus the underscore-prefixed markers.

## Relationship to the Connection Manager

The server wires both layers: the [Connection Manager](Connection-Manager) turns resolved configs into engines, while the resolver stays the pure lookup layer. Direct-URL support exists for backward compatibility with callers that bypass the vault.

## Known constraints

- `resolve()` raises when both arguments are `None`; unlike `ConnectionManager.engine()`, it has no environment-variable fallback.
- The underscore-marked fields are conventions, not schema; consumers should ignore unknown keys.

## Examples

Happy path:

```python
resolver.resolve(alias="analytics")
# -> {"jdbc_url": "...", "username": "...", "_source": "vault",
#     "_alias": "analytics", ...}
```

Edge cases:

```python
resolver.resolve()
# -> ValueError: Either alias or url must be provided
resolver.resolve(alias="ghost")
# -> ValueError: Alias 'ghost' not found in vault. Use vault_list to see available aliases.
```

## Dependencies

**Depends on:** [Vault Store](Vault-Store).

**Depended on by:** [MCP Server](MCP-Server), which instantiates the global resolver at startup.

## Change Impact

Pages referencing this module: [MCP Server](MCP-Server).

## See also

[Vault Store](Vault-Store) · [Connection Manager](Connection-Manager)
