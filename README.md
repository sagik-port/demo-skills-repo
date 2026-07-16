# AI Platform Ops

Claude Code plugin for AI platform operations: comprehensive toolkit for managing AI agents, costs, incidents, and prompts at scale with Port integration.

## What's here

This repository is a Claude Code plugin containing 5 operational skills bundled together for managing AI infrastructure:

- **Cost Analysis**: Query and break down AI token spend by team, model, and use case
- **Incident Triage**: Diagnose and triage production incidents; find runbooks and owners
- **Agent Monitoring**: Monitor agent health, performance, and behavioral drift
- **Prompt Library**: Search, version, and manage prompt templates
- **Model Evaluation**: Run structured evaluations and track model quality over time

## Installation

```bash
claude plugin install ai-platform-ops
```

Or load locally during development:
```bash
claude --plugin-dir ./
```

## Usage

All skills are available via Claude Code when the plugin is installed:

```
/ai-cost-analysis
/ai-incident-triage
/ai-agent-monitoring
/ai-prompt-library
/ai-model-evaluation
```

## Repository structure

```
.
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── .mcp.json                    # MCP server config (Port)
├── skills/
│   ├── ai-cost-analysis/
│   ├── ai-incident-triage/
│   ├── ai-agent-monitoring/
│   ├── ai-prompt-library/
│   └── ai-model-evaluation/
│       └── SKILL.md             # Each skill has a SKILL.md file
└── README.md                    # This file
```

## Configuration

### Port API credentials

Add to `.claude/settings.json`:

```json
{
  "credentials": {
    "port": {
      "client_id": "your-port-client-id",
      "client_secret": "your-port-client-secret"
    }
  }
}
```

To find your credentials:
1. Log into Port
2. Go to Settings → API → Create new API consumer
3. Copy client ID and secret
4. Add to settings.json

## Support

- Documentation: https://docs.getport.io
- Issues: https://github.com/sagik-port/demo-skills-repo/issues
- Contact: platform-team@port.io

## License

MIT
