# MOOC MCPs

Model Context Protocol (MCP) integrations bundled with the MOOC plugin. These define connections to external services and platforms.

## Available MCPs

### Port IO
- **Purpose**: Service catalog, entity queries, blueprints, workflow triggers
- **Config**: `port.json`
- **Endpoints**: Supports both US and IO regions
- **Authentication**: Via `.claude/settings.json` credentials

### Observability Stack
- **Purpose**: Metrics, logs, traces for AI agents and services
- **Services**: Datadog, New Relic, Grafana (configurable)
- **Config**: `observability.json`

## Structure

Each MCP config contains:
- `{service}.json`: Service endpoint, auth, and capability definitions
- `{service}.schema.json`: Input/output schemas for tools (optional)

## Adding an MCP

1. Create `{service}.json` with endpoint and auth config
2. (Optional) Add `{service}.schema.json` with tool schemas
3. Reference in parent plugin's configuration

MCPs are loaded at plugin initialization and available to all child skills.
