Secure DB Link is a local MCP server that sits between an agent and your databases. Reads run immediately. Every write is previewed, bound to a single-use confirmation token, and executed only after you approve it. Credentials live in your OS credential manager, never in chat history, logs, or tool responses.

## Start here

- [Getting Started](Getting-Started) — install the command, wire up an MCP client, register the first connection, run your first gated write.
- [Register Examples](Register-Examples) — per-driver registration snippets plus `.env`, `.properties`, and YAML imports.

## Components

- [MCP Server](MCP-Server) — the ten-tool surface, confirmation-token store, and CLI entry point.
- [Connection Manager](Connection-Manager) — engine building and caching from env vars and vault aliases.
- [SQL Classifier](SQL-Classifier) — safe / mutation / destructive / unknown routing.
- [Vault Store](Vault-Store) — keyring persistence and backend verification.
- [Config Parsers](Config-Parsers) — `.env`, `.properties`, and YAML extraction rules.
- [Path Guard](Path-Guard) — allow-list enforcement for file imports.
- [Connection Resolver](Connection-Resolver) — alias-versus-direct-URL resolution.
- [Credential Redaction](Credential-Redaction) — keeping secrets out of logs and errors.
- [Logging](Logging) — stderr-only structlog setup.
- [Update Check](Update-Check) — cached release awareness and explicit upgrades.

## For agents: OKF knowledge bundle

A machine-readable copy of this documentation lives in this wiki under `knowledge/` as an Open Knowledge Format bundle: twelve typed concepts split into `knowledge/components/` and `knowledge/guides/`, an entry index at `knowledge/index.md`, per-directory indexes, and an update history at [log](log). Human pages and bundle concepts cover the same modules; agents reading this repository as text should prefer the bundle.

## How to contribute

Documentation follows the Alliance wiki conventions: one component page per module under `Components/`, standard Markdown links only, and examples taken from the real source. Propose changes through pull requests on the [main repository](https://github.com/paulushcgcj/securedblink); see [CONTRIBUTING.md](https://github.com/paulushcgcj/securedblink/blob/main/CONTRIBUTING.md). Architectural decisions belong in Decisions pages using the decision-record format.
