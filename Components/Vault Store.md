# Vault Store

> **Type:** Component
> **Source:** `securedblink/vault/store.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

The persistence layer of the credential vault. Secrets go to the OS credential manager through the `keyring` library under the service name `securedblink`; a plaintext index at `~/.securedblink/aliases.json` tracks alias metadata, never secrets, so listings work without touching the keyring.

## Storage model

| Layer | Location | Contents |
|---|---|---|
| Secret | OS keyring, service `securedblink`, account = alias | JSON: `jdbc_url`, optional `username`, `password`, `driver` |
| Index | `~/.securedblink/aliases.json` | Per alias: `created_at` (ISO 8601 UTC) and `source` (`direct` or `path`) |

Index writes are atomic: JSON goes to a temp file first, then `replace()` renames it into place. A corrupt or unreadable index is treated as empty rather than fatal.

## Public interface

| Member | Purpose |
|---|---|
| `VaultStore.get(alias)` | Stored config dict or `None`; unparseable entries read as absent |
| `VaultStore.set(...)` | Lowercases the alias, refuses duplicates unless `overwrite=True`, writes keyring JSON plus index entry |
| `VaultStore.delete(alias)` | Removes the keyring entry and index entry; returns whether anything existed |
| `VaultStore.list_aliases()` | Sorted alias names from the index |
| `VaultStore.get_metadata(alias)`, `list_all_metadata()` | Index metadata only |
| `VaultStore.exists(alias)` | Index membership check |
| `get_vault_store()` | Process-wide singleton |

## Backend verification

Three functions decide whether storage may proceed:

- `_is_credentials_manager_available()` checks the concrete backend: macOS `Keychain`, Windows `WinVaultKeyring`, or Linux Secret Service (both the keyring 25 libsecret module and the legacy `secretstorage` path).
- `_is_backend_secure()` rejects plaintext fallback backends (`fail.Keyring`, `ChainerKeyring`) and unknown Linux backends.
- `verify_secure_backend()` combines both and raises `InsecureKeyringError` with platform-specific remediation text; on Linux it names gnome-keyring and libsecret.

The server calls `verify_secure_backend()` at startup and logs a warning on failure instead of exiting; individual vault tools then fail when invoked. Nothing is ever written to an insecure backend. Headless hosts without a credential daemon should use `DB_*` environment variables instead.

## Known constraints

- Duplicate detection consults the index, not the keyring. If `aliases.json` is deleted externally, a fresh process can re-register the same alias without `overwrite=True`, replacing the old keyring payload.
- Listing APIs return metadata only. Only `get()` reads secrets, and consumers such as the [Connection Manager](Connection-Manager) use it to build engines.
- macOS may prompt for Keychain access the first time a new binary reads an entry.

## Examples

Happy path, register and read back:

```python
vault = get_vault_store()
vault.set(
    alias="Analytics",
    jdbc_url="postgresql://db.example.com:5432/analytics",
    username="app_user",
    password="s3cret",
)
# Index now holds 'analytics' (lowercased); keyring holds the JSON payload.
config = vault.get("analytics")
# -> {"jdbc_url": "...", "username": "app_user", "password": "s3cret"}
```

Edge case, duplicate alias:

```python
vault.set(alias="analytics", jdbc_url="postgresql://host:5432/db")
# -> VaultStoreError: Alias 'analytics' already exists. Use overwrite=True to replace.
```

## Dependencies

**Depends on:** external `keyring`.

**Depended on by:** [MCP Server](MCP-Server) (vault tools and startup verification), [Connection Manager](Connection-Manager), [Connection Resolver](Connection-Resolver).

## Change Impact

Pages referencing this module: [Register Examples](Register-Examples), [Getting Started](Getting-Started), [MCP Server](MCP-Server).

## See also

[Config Parsers](Config-Parsers) · [Path Guard](Path-Guard) · [Credential Redaction](Credential-Redaction)
