# MOOC Skills

Operational skills bundled with the MOOC plugin. These are auto-discovered and invoked via the standard Skill tool.

## Available Skills

- `ai-cost-analysis`: Query and break down AI token spend by team, model, and use case
- `ai-incident-triage`: Triage AI-related production incidents using Port's service catalog
- `ai-agent-monitoring`: Surface health, drift, and usage signals for deployed AI agents
- `ai-prompt-library`: Search, add, update, and version prompt templates
- `ai-model-evaluation`: Run structured evaluations on model outputs

## Structure

Each skill folder contains:
- `SKILL.md`: Frontmatter and step-by-step instructions
- `references/`: Supporting docs (optional)

Skills inherit from the parent plugin's MCP and hook configurations.
