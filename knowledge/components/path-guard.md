---
type: Component
title: Path Guard
description: Restricts vault file imports to SECUREDBLINK_ALLOWED_ROOTS with symlink-safe containment checks.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/vault/pathguard.py
tags: [security, path-validation]
timestamp: 2026-08-24T09:30:00Z
---

# Path Guard

`securedblink.vault.pathguard` keeps `vault_register_from_path` from reading arbitrary files. Candidate paths must live under a directory in `SECUREDBLINK_ALLOWED_ROOTS` (colon-separated, `~` and `$VARS` expanded) before the [Config Parsers](/components/config-parsers.md) run.

# Schema

| Function | Purpose |
|---|---|
| `get_allowed_roots()` | Parse and normalize configured roots; empty list when unset |
| `is_path_allowed(path)` | Gate: roots set, file exists, real path contained |
| `validate_and_get_absolute_path(path)` | Gate plus resolved absolute path |
| `check_traversal_safety(path, root)` | Advisory explicit `..` check |

Containment compares `os.path.commonpath([real_path, root]) == root` after both sides are normalized and the file side passes through `os.path.realpath`, so symlinks cannot smuggle paths outside the roots. Failures raise `ValueError` naming the problem and the configured roots. An empty variable disables all path-based imports; there is no default root.

# Examples

```python
validate_and_get_absolute_path("~/configs/analytics.env")   # allowed
is_path_allowed("~/configs/link.env")                       # symlink to /srv/private/real.env
# -> False
```

Change Impact: documented from the user's side in [Register Examples](/guides/register-examples.md); enforced inside [MCP Server](/components/mcp-server.md).

# Citations

[1] securedblink/vault/pathguard.py
