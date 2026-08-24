# Logging

> **Type:** Component
> **Source:** `securedblink/log.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

structlog configuration shared by every module, with one hard rule: everything goes to stderr. stdout belongs to the MCP stdio protocol; a stray `print` there corrupts the channel the client reads and can kill the session.

## Configuration

`configure_logging()` runs at import time and installs:

- `add_log_level`, ISO timestamps, stack info, and exception-formatting processors
- `ConsoleRenderer(colors=False)` so terminal, CI, and captured output render identically
- a filtering bound logger at `logging.INFO`

`get_logger(name)` returns a module-scoped logger (`securedblink.server`, `securedblink.connections`, ...). Lines are human-readable key/value output, not JSON.

## Why stderr only

The `_StderrLogger` resolves `sys.stderr` at call time rather than capturing it once, which keeps output visible under pytest's `capsys`/`capfd`. Every level method, `debug` through `critical`, funnels into one `msg()` write followed by a flush.

## Known constraints

- The level is fixed for the process; there is no runtime verbosity switch.
- Loggers are not cached on first use, so late reconfiguration applies to existing loggers too.
- No buffering or rotation: each message is a direct stderr write.

## Examples

Happy path, a structured warning:

```python
log = get_logger("securedblink.server")
log.warning("vault_register_failed", alias="analytics", error="VaultStoreError")
# stderr: timestamped, level-tagged key/value line; stdout untouched
```

Edge case, protocol discipline:

```python
log.info("server_started")   # correct: visible in client logs via stderr
print("ready")               # wrong: injected into the stdio protocol stream
```

## Dependencies

**Depends on:** external `structlog`.

**Depended on by:** every module in the package; [MCP Server](MCP-Server) relies on it for CLI output and update notices.

## Change Impact

Pages referencing this module: [MCP Server](MCP-Server).

## See also

[MCP Server](MCP-Server)
