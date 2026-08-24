---
type: Component
title: SQL Classifier
description: Classifies a SQL statement as safe, mutation, destructive, or unknown from its leading keyword.
resource: file:///Users/pcruz/Repos/paulushcgcj/securedblink/securedblink/classifier.py
tags: [sql, security, classification]
timestamp: 2026-08-24T09:30:00Z
---

# SQL Classifier

`securedblink.classifier.classify(sql)` strips comments, takes the first keyword, and returns `"safe"`, `"mutation"`, `"destructive"`, or `"unknown"`. The [MCP Server](/components/mcp-server.md) routes only `safe` statements to `query`; unknown statements are gated like mutations, so classification fails closed.

# Schema

| Kind | Keywords |
|---|---|
| SAFE | SELECT, EXPLAIN, SHOW, DESCRIBE, DESC, PRAGMA, WITH |
| MUTATION | INSERT, UPDATE, DELETE, UPSERT, MERGE, REPLACE |
| DESTRUCTIVE | DROP, TRUNCATE, ALTER, CREATE, GRANT, REVOKE, RENAME, COMMENT |

`WITH` statements are scanned in full for any MUTATION or DESTRUCTIVE keyword on word boundaries; PostgreSQL data-modifying CTEs therefore classify as `mutation`. Word boundaries prevent partial matches such as `created_at` triggering `CREATE`.

# Examples

```python
classify("SELECT count(*) FROM orders")            # -> "safe"
classify("WITH del AS (DELETE FROM orders RETURNING *) SELECT * FROM del")
# -> "mutation"
classify("VACUUM ANALYZE orders")                  # -> "unknown", gated downstream
```

Constraints: only the leading keyword decides for non-WITH statements (semicolon-chained strings are judged by their first word), and benign WITH queries containing words like `COMMENT` cost an unnecessary approval prompt rather than unsupervised execution.

Change Impact: underpins the read/write split documented in [Getting Started](/guides/getting-started.md).

# Citations

[1] securedblink/classifier.py
