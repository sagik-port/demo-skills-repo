# AI Platform Ops - Multi-Plugin Repository

A collection of Claude Code plugins for AI platform operations. This repository contains multiple specialized plugins for different aspects of AI infrastructure management.

## Available Plugins

### 1. **AI Operations** (`ai-operations`)
Operational and monitoring toolkit for managing AI infrastructure in production.

**Skills:**
- `/ai-operations:ai-cost-analysis` — Query and break down AI token spend by team, model, and use case
- `/ai-operations:ai-incident-triage` — Diagnose and triage production incidents; find runbooks and owners
- `/ai-operations:ai-agent-monitoring` — Monitor agent health, performance, and behavioral drift

**Installation:**
```bash
claude plugin install ai-operations
```

### 2. **AI Assets** (`ai-assets`)
Asset management toolkit for organizing and evaluating AI models and prompts.

**Skills:**
- `/ai-assets:ai-prompt-library` — Search, version, and manage prompt templates
- `/ai-assets:ai-model-evaluation` — Run structured evaluations and track model quality over time

**Installation:**
```bash
claude plugin install ai-assets
```

### 3. **AI Platform Ops** (`ai-platform-ops`)
Unified plugin containing all 5 skills in one package.

**Skills:**
- `/ai-platform-ops:ai-cost-analysis`
- `/ai-platform-ops:ai-incident-triage`
- `/ai-platform-ops:ai-agent-monitoring`
- `/ai-platform-ops:ai-prompt-library`
- `/ai-platform-ops:ai-model-evaluation`

**Installation:**
```bash
claude plugin install ai-platform-ops
```

## Repository Structure

```
.
├── plugins/
│   ├── ai-operations/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── ai-cost-analysis/SKILL.md
│   │       ├── ai-incident-triage/SKILL.md
│   │       └── ai-agent-monitoring/SKILL.md
│   │
│   └── ai-assets/
│       ├── .claude-plugin/plugin.json
│       └── skills/
│           ├── ai-prompt-library/SKILL.md
│           └── ai-model-evaluation/SKILL.md
│
├── skills/                    # Original unified skills
│   ├── ai-cost-analysis/SKILL.md
│   ├── ai-incident-triage/SKILL.md
│   ├── ai-agent-monitoring/SKILL.md
│   ├── ai-prompt-library/SKILL.md
│   └── ai-model-evaluation/SKILL.md
│
├── .claude-plugin/            # Unified plugin
│   └── plugin.json
│
├── port.yml                   # GitHub integration mapping
└── README.md                  # This file
```

## Plugin Distribution Strategy

- **AI Operations (3 skills)**: Reactive, operational workflows for incident response and cost monitoring
- **AI Assets (2 skills)**: Proactive asset management for templates and model quality
- **AI Platform Ops (5 skills)**: Complete unified plugin with all capabilities

Install individual plugins for focused use cases, or the unified plugin for complete functionality.

## Configuration

### Port API Credentials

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

## Supports

- Documentation: https://docs.getport.io
- Issues: https://github.com/sagik-port/demo-skills-repo/issues
- Contact: platform-team@port.io

## License

MIT 
