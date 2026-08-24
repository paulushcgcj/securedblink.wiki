# Update Check

> **Type:** Component
> **Source:** `securedblink/update.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

Opt-in-feeling release awareness: the CLI compares the installed version against PyPI at most once a day, never blocks, and upgrades only when explicitly asked with `--apply`. Network problems degrade to a logged notice.

## Behavior

| Aspect | Rule |
|---|---|
| Source of truth | PyPI JSON API (`pypi.org/pypi/securedblink/json`), 2 second timeout |
| Version selection | Highest stable release only; prereleases and unparsable versions are ignored |
| Caching | `~/.cache/securedblink/update.json`, honored for 24 hours, invalidated when the installed version changes |
| Opt-out | `SECUREDBLINK_NO_UPDATE_CHECK=1` marks the result `skipped` |
| Failures | Recorded on the status object as `error`; never raised |
| Upgrade | `apply_uv_upgrade()` runs `uv tool upgrade securedblink` from a temp directory |

`check_for_update()` returns an `UpdateStatus` dataclass: `installed_version`, `latest_version`, `update_available`, `checked_at`, `skipped`, `error`. Cache writes that fail (read-only home directory) are swallowed. Tests can redirect the cache with `SECUREDBLINK_UPDATE_CACHE_PATH`.

## Integration points

- `cli_main` prints an update notice before any subcommand except `update` itself.
- `securedblink update` reports status; `--apply` performs the upgrade. For non-uv installations, `installation_guidance()` names the uvx or standalone-binary path instead.

## Known constraints

- Version comparison handles stable `x.y.z` and `.postN` forms; other PEP 440 shapes count as unparsable and suppress the "update available" verdict.
- The standalone binary cannot self-upgrade; guidance points to GitHub releases.
- `installed_version()` reports `unknown` in a source checkout, which also suppresses update verdicts.

## Examples

Happy path:

```bash
$ securedblink update
Update available: 0.1.0 → 0.1.1.
Run `securedblink update --apply` to update explicitly.
If installed with uv, run: uv tool upgrade securedblink
If using uvx, run: uvx securedblink@latest
If using the standalone securedblink binary, download a newer release from GitHub.
```

Edge case, offline:

```bash
$ securedblink update
Update check skipped: Could not check PyPI: <urlopen error ...>
```

## Dependencies

**Depends on:** standard library only (`urllib`, `subprocess`, `json`, `importlib.metadata`).

**Depended on by:** [MCP Server](MCP-Server) (`cli_main`, `_notify_update`).

## Change Impact

Pages referencing this module: [MCP Server](MCP-Server).

## See also

[MCP Server](MCP-Server)
