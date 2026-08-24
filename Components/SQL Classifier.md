# SQL Classifier

> **Type:** Component
> **Source:** `securedblink/classifier.py`
> **Last updated:** 2026-08-24
> **Status:** Current

## Overview

One function, four outcomes. `classify(sql)` inspects the first keyword of a statement and returns `"safe"`, `"mutation"`, `"destructive"`, or `"unknown"`. The [MCP Server](MCP-Server) routes only `"safe"` statements to `query`; everything else lands in the gated preview-and-approval lane, including `"unknown"`.

## Keyword sets

| Kind | Keywords |
|---|---|
| `SAFE` | SELECT, EXPLAIN, SHOW, DESCRIBE, DESC, PRAGMA, WITH |
| `MUTATION` | INSERT, UPDATE, DELETE, UPSERT, MERGE, REPLACE |
| `DESTRUCTIVE` | DROP, TRUNCATE, ALTER, CREATE, GRANT, REVOKE, RENAME, COMMENT |

## Classification rules

1. Line comments (`--`) and block comments (`/* */`) are stripped first.
2. The first word is uppercased and matched against the sets above.
3. `WITH` gets special treatment: the full statement is scanned for any `MUTATION` or `DESTRUCTIVE` keyword on word boundaries. PostgreSQL data-modifying CTEs such as `WITH del AS (DELETE FROM t ...) SELECT ...` therefore classify as `mutation`, not `safe`.

Anything unrecognized returns `"unknown"` and is treated as a mutation downstream. The design fails closed: an unclassifiable statement never runs without approval.

## Known constraints

- The `WITH` scan is keyword-based. A benign query whose text merely contains words like `COMMENT` or `RENAME` (as an alias, for example) classifies as `mutation`; the cost is an unnecessary approval prompt, never unsupervised execution.
- Only the leading keyword decides the class for non-WITH statements; a semicolon-chained string is judged by its first word.
- Word boundaries prevent partial matches (`created_at` does not trigger `CREATE`).

## Examples

Happy path, plain read:

```python
classify("SELECT count(*) FROM orders")
# -> "safe"
```

Edge case, data-modifying CTE:

```python
classify("WITH del AS (DELETE FROM orders RETURNING *) SELECT count(*) FROM del")
# -> "mutation"
classify("VACUUM ANALYZE orders")
# -> "unknown", which the server gates like a mutation
```

## Dependencies

**Depends on:** standard library only (`re`, `typing`).

**Depended on by:** [MCP Server](MCP-Server); both `query` and `preview_mutation` call `classify()` before touching a database.

## Change Impact

Pages referencing this module: [Getting Started](Getting-Started), [MCP Server](MCP-Server).

## See also

[MCP Server](MCP-Server)
