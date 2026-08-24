---
type: Component
title: Credential Redaction
description: Scrubs passwords from URLs, dictionaries, and exception messages before they reach logs or responses.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/vault/redact.py
tags: [security, redaction]
timestamp: 2026-08-24T09:30:00Z
---

# Credential Redaction

`securedblink.vault.redact` enforces the "secrets never surface" guarantee. Helpers replace password material with `[REDACTED]` wherever URLs, dicts, or exceptions might reach logs or tool output. The [MCP Server](/components/mcp-server.md) wraps vault errors with `redact_exception`.

# Schema

| Function | Purpose |
|---|---|
| `redact_string(value)` | URL masking: `user:pass@` becomes `user:[REDACTED]@` |
| `redact_connection_dict(conn)` | Recursive dict scrubbing; keys containing `password`, `passwd`, `pwd`, `secret`, `token`, `api_key`, `apikey` lose their values |
| `redact_for_logging(obj)` | Any object made log-safe (dict, list, tuple, string) |
| `redact_exception(exc)` | Redacted `str(exc)` including `password=...` fragments |

Matching is case-insensitive; nested structures recurse to depth 10.

# Examples

```python
redact_string("postgresql://app_user:s3cret@db.example.com:5432/analytics")
# -> "postgresql://app_user:[REDACTED]@db.example.com:5432/analytics"
redact_exception(RuntimeError("login failed: password=s3cret host=db1"))
# -> "login failed: password=[REDACTED] host=db1"
```

Constraints: URLs without an `@` pass through untouched and usernames stay visible; encoded or split secrets are undetectable.

Change Impact: supports the security model in [Getting Started](/guides/getting-started.md).

# Citations

[1] securedblink/vault/redact.py
