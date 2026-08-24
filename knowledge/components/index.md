# Components

* [MCP Server](mcp-server.md) - FastMCP definition, ten tools, confirmation-token store, CLI entry point.
* [Connection Manager](connection-manager.md) - Engine building and caching from DB_* env vars and vault aliases.
* [SQL Classifier](sql-classifier.md) - Safe / mutation / destructive / unknown statement classification.
* [Vault Store](vault-store.md) - Keyring-backed credential storage with backend verification.
* [Config Parsers](config-parsers.md) - .env, .properties, and YAML connection extraction.
* [Path Guard](path-guard.md) - Allow-list enforcement with symlink-safe containment.
* [Connection Resolver](connection-resolver.md) - Alias-versus-direct-URL config resolution.
* [Credential Redaction](credential-redaction.md) - Password scrubbing for logs and error messages.
* [Logging](logging.md) - stderr-only structlog configuration.
* [Update Check](update-check.md) - Daily-cached PyPI release comparison and explicit uv upgrade.
