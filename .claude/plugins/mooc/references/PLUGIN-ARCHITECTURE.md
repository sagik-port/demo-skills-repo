# Plugin Architecture & Best Practices

## Overview

Plugins are containers for related operational capabilities. They bundle skills, MCPs, hooks, and configurations into a cohesive system.

## Plugin Structure

```
.claude/plugins/
  <plugin-name>/
    PLUGIN.md              # required: frontmatter + overview
    skills/                # optional: bundled skills
      README.md
      <skill-name>/
        SKILL.md
        references/
    mcps/                  # optional: MCP integrations
      README.md
      <service>.json       # MCP config
      <service>.schema.json
    hooks/                 # optional: automation triggers
      README.md
      <hook-name>.json     # hook definitions
    config/                # optional: plugin settings
      <feature>.json       # config files
    references/            # optional: docs & guides
      <topic>.md
```

## Component Responsibilities

### PLUGIN.md
- Plugin metadata (name, version, category)
- High-level overview and use cases
- List of bundled skills, MCPs, and hooks
- Installation and usage instructions

### skills/
- Operational workflows invoked via `/skill-name`
- Each skill is self-contained with its own SKILL.md
- Skills can use parent plugin's MCPs and hooks
- Structure mirrors `.claude/skills/` but lives within plugin scope

### mcps/
- External service integrations (Port, Datadog, Slack, etc.)
- Each MCP is defined as a JSON config
- Schemas describe available tools and data models
- Shared across all skills and hooks in the plugin
- Authentication is inherited from parent plugin config

### hooks/
- Automated event triggers (no user invocation required)
- Disabled by default; enabled in settings.local.json
- Can invoke skills, call MCPs, or send notifications
- Each hook is defined as a JSON config with triggers and actions

### config/
- Feature-specific settings (thresholds, rules, routing)
- JSON files for machine readability
- Override via environment vars or settings.json
- Version control friendly (no secrets)

### references/
- Guides, troubleshooting, architecture docs
- Markdown for human readability
- Loaded by skills/hooks at runtime if needed
- Can include diagrams, examples, runbooks

## Design Principles

### 1. Composition Over Inheritance
- Plugins bundle capabilities, not create new types
- Skills within a plugin are independent, not shared state
- MCPs are consumed, not extended

### 2. Configuration Over Code
- Settings in JSON files, not hardcoded values
- Allow environment variable overrides
- Support feature flags and gradual rollout

### 3. Convention Over Configuration
- Use standard naming (config/, skills/, mcps/, hooks/)
- Follow frontmatter format from PLUGIN.md / SKILL.md
- Default to disabled for hooks (safety first)

### 4. Isolation & Decoupling
- Skills can run independently of hooks
- MCPs are swappable (Datadog vs. New Relic)
- Plugin can be disabled without affecting others

### 5. Observability Built-In
- All hooks log actions (success, failure, metrics)
- Skills produce structured output (markdown, JSON)
- Errors are verbose and actionable

## Naming Conventions

- Plugin names: kebab-case, descriptive (e.g., `mooc`, `observability-stack`)
- Skill names: kebab-case with domain prefix (e.g., `mooc:cost-analysis`, or just `ai-cost-analysis`)
- Hook names: kebab-case with trigger context (e.g., `cost-alerts`, `incident-detection`)
- Config files: kebab-case matching hook/feature name (e.g., `cost-alerts.json`)

## MCP Context Inheritance

Skills and hooks automatically inherit:
- Parent plugin's MCP configurations
- Credentials from `.claude/settings.json`
- Environment variables
- Authentication context

Example: MOOC plugin's cost-analysis skill can call Port IO MCPs without additional config.

## Hook Execution Context

Hooks have access to:
- Trigger metadata (timestamp, metric value, threshold)
- Parent plugin's MCPs
- Configured actions (alert, log, notify)
- Credentials for external services (Slack, PagerDuty, email)

## Adding to an Existing Plugin

1. **New skill**: Add folder under `skills/` with SKILL.md and optional references/
2. **New MCP**: Add JSON config under `mcps/` with service endpoint and auth
3. **New hook**: Add JSON config under `hooks/` with trigger and action rules
4. **New config**: Add JSON file under `config/` with feature settings
5. **Update PLUGIN.md**: List the new component in the overview

## Extensibility

### Forking a Plugin
Create a new plugin that imports skills/hooks from another:
```json
// config/imports.json
{
  "extends": "mooc",
  "hooks": {
    "custom-alert": { "enabled": true }
  }
}
```

### Multi-Region Deployment
Override MCP endpoints per region:
```json
// mcps/port.json
{
  "endpoints": {
    "us": "https://api.getport.io",
    "io": "https://api.eu.getport.io"
  }
}
```

## Versioning

Plugins use semantic versioning (MAJOR.MINOR.PATCH):
- MAJOR: Breaking changes (removed skills/MCPs)
- MINOR: New features (new skills, hooks)
- PATCH: Bug fixes, config updates

Update version in PLUGIN.md frontmatter when releasing changes.
