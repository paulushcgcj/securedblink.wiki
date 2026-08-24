---
type: Component
title: Update Check
description: Daily-cached PyPI release comparison with explicit uv upgrade support.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/update.py
tags: [updates, pypi, cli]
timestamp: 2026-08-24T09:30:00Z
---

# Update Check

`securedblink.update` compares the installed version against the PyPI JSON API (2 second timeout), at most once per day, and never blocks. Failures degrade to a logged notice.

# Schema

| Aspect | Rule |
|---|---|
| Version selection | Highest stable release; prereleases ignored |
| Cache | `~/.cache/securedblink/update.json`, 24 hour validity, version-sensitive, redirect via `SECUREDBLINK_UPDATE_CACHE_PATH` |
| Opt-out | `SECUREDBLINK_NO_UPDATE_CHECK=1` marks results `skipped` |
| Upgrade | `apply_uv_upgrade()` runs `uv tool upgrade securedblink` from a temp directory |

`check_for_update()` returns an `UpdateStatus` (`installed_version`, `latest_version`, `update_available`, `checked_at`, `skipped`, `error`). The CLI prints notices before subcommands except `update`; `--apply` upgrades, and `installation_guidance()` covers uvx and standalone-binary installs.

# Examples

```bash
$ securedblink update
Update available: 0.1.0 → 0.1.1.
Run `securedblink update --apply` to update explicitly.
```

Constraints: unparsable versions suppress the verdict; the standalone binary cannot self-upgrade; source checkouts report `unknown`.

Change Impact: wired into `cli_main` in [MCP Server](/components/mcp-server.md).

# Citations

[1] securedblink/update.py
