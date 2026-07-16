# AI Platform Ops - Multi-Plugin Repository

A collection of Claude Code plugins for AI platform operations, defined in a single `.claude-plugin/plugin.json` manifest.

## Available Plugins

### 1. **AI Platform Ops** (Unified - 5 skills)
Complete toolkit for AI infrastructure management.

**Skills:**
- `/ai-cost-analysis` — Query and break down AI token spend
- `/ai-incident-triage` — Diagnose and triage production incidents
- `/ai-agent-monitoring` — Monitor agent health and performance
- `/ai-prompt-library` — Search and manage prompt templates
- `/ai-model-evaluation` — Run evaluations and track model quality

**Installation:**
```bash
claude plugin install ai-platform-ops
```

### 2. **AI Operations** (3 skills - Operational focus)
Reactive workflows for production management.

**Skills:**
- `/ai-cost-analysis` — Cost analysis and monitoring
- `/ai-incident-triage` — Incident diagnosis and triage
- `/ai-agent-monitoring` — Agent health monitoring

**Installation:**
```bash
claude plugin install ai-operations
```

### 3. **AI Assets** (2 skills - Asset management)
Proactive workflows for prompt and model management.

**Skills:**
- `/ai-prompt-library` — Prompt template management
- `/ai-model-evaluation` — Model evaluation and benchmarking

**Installation:**
```bash
claude plugin install ai-assets
```

## Distribution Strategy

- **AI Operations (3 skills)**: Operational/reactive workflows
- **AI Assets (2 skills)**: Asset/proactive workflows
- **AI Platform Ops (5 skills)**: Complete unified package

Choose the plugin that matches your use case, or install the unified plugin for all capabilities.

## Repository Structure

```
.
├── .claude-plugin/
│   └── plugin.json              # Defines all 3 plugins
├── skills/
│   ├── ai-cost-analysis/SKILL.md
│   ├── ai-incident-triage/SKILL.md
│   ├── ai-agent-monitoring/SKILL.md
│   ├── ai-prompt-library/SKILL.md
│   └── ai-model-evaluation/SKILL.md
├── port.yml                     # GitHub integration mapping
└── README.md                    # This file
```

All plugins share the same skills directory and are defined together in the plugin manifest.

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

## Support

- Documentation: https://docs.getport.io
- Issues: https://github.com/sagik-port/demo-skills-repo/issues
- Contact: platform-team@port.io

## License

MIT
