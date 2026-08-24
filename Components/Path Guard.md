# Path Guard

> **Type:** Component
> **Source:** `securedblink/vault/pathguard.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

Keeps `vault_register_from_path` from reading arbitrary files. Every candidate path must live under a directory listed in `SECUREDBLINK_ALLOWED_ROOTS` before the [Config Parsers](Config-Parsers) touch it. Symlinks are resolved with `os.path.realpath` before containment is judged, so a link pointing outside the roots cannot smuggle a path through.

## Public interface

| Function | Purpose |
|---|---|
| `get_allowed_roots()` | Parses `SECUREDBLINK_ALLOWED_ROOTS` (colon-separated); expands `~` and `$VARS`; returns absolute roots, empty list when unset |
| `is_path_allowed(path)` | Full gate: roots configured, file exists, real path contained in a root |
| `validate_and_get_absolute_path(path)` | Runs the gate and returns the resolved absolute path |
| `check_traversal_safety(path, root)` | Standalone `..` traversal check against one root |

## Containment rule

Both sides are normalized with `expanduser`, `expandvars`, and `abspath`; the file side is additionally passed through `realpath`. Containment then requires `os.path.commonpath([real_path, root]) == root`, with the root padded to a directory boundary. On Windows, pairs on different drives raise inside `commonpath` and are skipped rather than crashing the check.

Failures surface as `ValueError` with actionable text: variable not configured, file not found, or path outside every root (the message echoes the configured roots).

## Known constraints

- Colon separation means a root containing a literal colon cannot be expressed.
- An empty or unset `SECUREDBLINK_ALLOWED_ROOTS` disables all path-based imports; there is no implicit default root.
- `check_traversal_safety` is an advisory helper; the enforced gate is the commonpath containment.

## Examples

Happy path:

```bash
export SECUREDBLINK_ALLOWED_ROOTS="$HOME/configs:/srv/app/config"
validate_and_get_absolute_path("~/configs/analytics.env")
# -> /Users/me/configs/analytics.env (allowed: real path sits under ~/configs)
```

Edge case, symlink escape:

```bash
ln -s /srv/private/real.env ~/configs/link.env
is_path_allowed("~/configs/link.env")
# -> False: realpath resolves to /srv/private/real.env,
#    which sits under none of the allowed roots
```

## Dependencies

**Depends on:** standard library only (`os`).

**Depended on by:** [MCP Server](MCP-Server) (`vault_register_from_path`) and the CLI `register-from-path` subcommand; feeds validated paths to the [Config Parsers](Config-Parsers).

## Change Impact

Pages referencing this module: [Register Examples](Register-Examples), [Getting Started](Getting-Started), [MCP Server](MCP-Server).

## See also

[Config Parsers](Config-Parsers) · [Vault Store](Vault-Store)
