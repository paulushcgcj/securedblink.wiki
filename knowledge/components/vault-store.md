---
type: Component
title: Vault Store
description: Keyring-backed credential storage with an atomic plaintext index of alias metadata.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/vault/store.py
tags: [keyring, vault, security]
timestamp: 2026-08-24T09:30:00Z
---

# Vault Store

`securedblink.vault.store.VaultStore` persists secrets in the OS credential manager under the keyring service name `securedblink` and tracks alias metadata in `~/.securedblink/aliases.json`. The index never holds secrets.

# Schema

| Layer | Location | Contents |
|---|---|---|
| Secret | Keyring, service `securedblink`, account = alias | JSON: `jdbc_url`, optional `username`, `password`, `driver` |
| Index | `~/.securedblink/aliases.json` | `created_at` (ISO 8601 UTC), `source` (`direct` or `path`) |

Key members: `get(alias)`, `set(alias, jdbc_url, username?, password?, driver?, source?, overwrite?)`, `delete(alias)`, `list_aliases()`, `get_metadata(alias)`, `list_all_metadata()`, `exists(alias)`, plus the `get_vault_store()` singleton. Index writes go through a temp file and atomic rename; a corrupt index reads as empty.

Backend verification refuses insecure storage: `verify_secure_backend()` accepts macOS Keychain, Windows Credential Manager, and Linux Secret Service, rejects the `fail.Keyring` and `ChainerKeyring` fallbacks, and raises `InsecureKeyringError` with platform-specific remediation. Startup logs a warning instead of exiting; vault tools fail when called.

# Examples

```python
vault.set(alias="Analytics", jdbc_url="postgresql://host:5432/db",
          username="app_user", password="s3cret")
vault.get("analytics")     # -> {"jdbc_url": "...", "username": "...", "password": "..."}
vault.set(alias="analytics", jdbc_url="...")   # duplicate
# -> VaultStoreError: Alias 'analytics' already exists. Use overwrite=True to replace.
```

Constraints: duplicate detection consults the index (deleting `aliases.json` allows silent re-registration); listing APIs return metadata only; macOS may prompt on first keyring access.

Change Impact: consumed by [Connection Manager](/components/connection-manager.md), [Connection Resolver](/components/connection-resolver.md), and the vault tools in [MCP Server](/components/mcp-server.md).

# Citations

[1] securedblink/vault/store.py
