# securedblink Knowledge Bundle

Agent-readable documentation for securedblink, an MCP database gateway where reads run free and writes require preview, token, and explicit human approval.

## Guides

* [Getting Started](guides/getting-started.md) - Install, configure an MCP client, register the first connection, run the first gated write.
* [Register Examples](guides/register-examples.md) - Per-driver vault registration examples and config-file imports.

## Components

* [MCP Server](components/mcp-server.md) - FastMCP definition, ten tools, confirmation-token store, CLI entry point.
* [Connection Manager](components/connection-manager.md) - Engine building and caching from DB_* env vars and vault aliases.
* [SQL Classifier](components/sql-classifier.md) - Safe / mutation / destructive / unknown statement classification.
* [Vault Store](components/vault-store.md) - Keyring-backed credential storage with backend verification.
* [Config Parsers](components/config-parsers.md) - .env, .properties, and YAML connection extraction.
* [Path Guard](components/path-guard.md) - Allow-list enforcement with symlink-safe containment.
* [Connection Resolver](components/connection-resolver.md) - Alias-versus-direct-URL config resolution.
* [Credential Redaction](components/credential-redaction.md) - Password scrubbing for logs and error messages.
* [Logging](components/logging.md) - stderr-only structlog configuration.
* [Update Check](components/update-check.md) - Daily-cached PyPI release comparison and explicit uv upgrade.
