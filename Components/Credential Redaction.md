# Credential Redaction

> **Type:** Component
> **Source:** `securedblink/vault/redact.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

Defense in depth for the "secrets never surface" guarantee. Wherever a URL, dictionary, or exception message might reach logs or tool responses, these helpers replace password material with `[REDACTED]`. The [MCP Server](MCP-Server) wraps vault errors with `redact_exception` before returning them to the agent.

## What gets redacted

| Input shape | Treatment |
|---|---|
| URL with credentials | `postgresql://user:pass@host` becomes `postgresql://user:[REDACTED]@host` |
| Dict keys named `password`, `passwd`, `pwd`, `secret`, `token`, `api_key`, `apikey` | Value replaced wholesale, key kept |
| Nested dicts, lists, tuples | Recursed; recursion capped at depth 10 |
| Exception messages | URL pattern plus `password=...` and `"password": "..."` fragments masked |

Matching is case-insensitive throughout.

## Public interface

| Function | Purpose |
|---|---|
| `redact_string(value)` | URL-credential masking for any string |
| `redact_connection_dict(conn)` | Recursive dict scrubbing |
| `redact_for_logging(obj)` | Any object (dict, list, tuple, string, other) made log-safe |
| `redact_exception(exc)` | Redacted `str(exc)` for error surfacing |

## Known constraints

- The URL pattern masks everything between the username colon and the next `@`; URLs without an `@` pass through untouched, and usernames stay visible.
- Field-name matching is substring-based (`db_password` matches), but transformed secrets (encoded or split values) are not detectable.
- Beyond depth 10 a marker value replaces the subtree; deep payloads lose fidelity in exchange for guaranteed termination.

## Examples

Happy path, safe log line:

```python
redact_string("postgresql://app_user:s3cret@db.example.com:5432/analytics")
# -> "postgresql://app_user:[REDACTED]@db.example.com:5432/analytics"
```

Edge case, exception carrying credentials:

```python
redact_exception(RuntimeError("login failed: password=s3cret host=db1"))
# -> "login failed: password=[REDACTED] host=db1"
```

## Dependencies

**Depends on:** standard library only (`re`, `typing`).

**Depended on by:** [MCP Server](MCP-Server), which redacts errors from `vault_register_from_path` before returning them.

## Change Impact

Pages referencing this module: [Getting Started](Getting-Started) (security model), [MCP Server](MCP-Server).

## See also

[Vault Store](Vault-Store) · [Path Guard](Path-Guard)
