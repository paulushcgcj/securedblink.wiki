---
type: Component
title: Logging
description: structlog configuration writing every log line to stderr, keeping stdout clean for the MCP stdio protocol.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/log.py
tags: [logging, structlog, stderr]
timestamp: 2026-08-24T09:30:00Z
---

# Logging

`securedblink.log` configures structlog at import time with one hard rule: everything goes to stderr. stdout belongs to the MCP stdio protocol; stray output there corrupts the channel the client reads.

# Schema

- Processors: log level, ISO timestamps, stack info, exception formatting.
- Renderer: `ConsoleRenderer(colors=False)` for identical terminal, CI, and captured output.
- Level: `logging.INFO`, fixed for the process.
- `_StderrLogger` resolves `sys.stderr` at call time (pytest `capsys`/`capfd` friendly) and flushes per line; all level methods funnel into one `msg()`.
- `get_logger(name)` returns module-scoped bound loggers (`securedblink.server`, ...).

# Examples

```python
log.warning("vault_register_failed", alias="analytics", error="VaultStoreError")
# stderr key/value line; stdout untouched
```

Change Impact: [MCP Server](/components/mcp-server.md) depends on it for CLI output and update notices.

# Citations

[1] securedblink/log.py
