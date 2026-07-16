# AI Platform Ops Plugin

Comprehensive toolkit for managing AI agents, costs, incidents, and prompts at scale. Integrates with Port to provide unified visibility and control over your AI infrastructure.

## What's included

### Skills

- **`/ai-platform-ops:cost-analysis`** — Query and break down AI token spend by team, model, and use case
- **`/ai-platform-ops:incident-triage`** — Diagnose and triage production incidents; find runbooks and owners
- **`/ai-platform-ops:agent-monitoring`** — Monitor agent health, performance, and behavioral drift
- **`/ai-platform-ops:prompt-library`** — Search, version, and manage prompt templates
- **`/ai-platform-ops:model-evaluation`** — Run structured evaluations and track model quality over time

### MCP Integration

- **Port IO**: Connects to your Port service catalog for entity queries, runbook lookup, and incident tracking

### Hooks

- Cost monitoring hooks (disabled by default)
- Incident detection hooks (disabled by default)

## Installation

### Prerequisites

- Claude Code installed (v2.1.0+)
- Port workspace or sandbox access
- Port API credentials (client ID and secret)

### Quick start

1. **Install the plugin**:
   ```bash
   claude plugin install ai-platform-ops
   ```

2. **Configure Port credentials**:
   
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

3. **Reload plugins**:
   ```
   /reload-plugins
   ```

4. **Test a skill**:
   ```
   /ai-platform-ops:cost-analysis
   ```

## Usage

All skills are namespaced under `/ai-platform-ops:`:

```
/ai-platform-ops:cost-analysis                    # Query spend by team, model, agent
/ai-platform-ops:incident-triage                  # Diagnose production issues
/ai-platform-ops:agent-monitoring                 # Check agent health and drift
/ai-platform-ops:prompt-library                   # Search and manage prompts
/ai-platform-ops:model-evaluation                 # Run evals and track quality
```

### Example: Query AI costs

```
/ai-platform-ops:cost-analysis

> This month, by team
```

Claude will:
1. Fetch cost data from Port
2. Aggregate by team
3. Show top spenders and month-over-month trends
4. Flag any anomalies

### Example: Triage an incident

```
/ai-platform-ops:incident-triage

> pr-reviewer agent is timing out
```

Claude will:
1. Find the service in Port
2. Get the owner and on-call contact
3. Link relevant runbooks
4. Suggest diagnostic steps

### Example: Check agent health

```
/ai-platform-ops:agent-monitoring

> Health check for all agents
```

Claude will:
1. List all registered agents
2. Get recent metrics (error rate, latency, throughput)
3. Flag any with degraded status
4. Show trend over 24 hours

## Configuration

### MCP credentials

The plugin expects Port API credentials in `~/.claude/settings.json`:

```json
{
  "credentials": {
    "port": {
      "client_id": "your-client-id",
      "client_secret": "your-client-secret"
    }
  }
}
```

To find your credentials:
1. Log into Port
2. Go to Settings → API → Create new API consumer
3. Copy client ID and secret
4. Add to settings.json

### Enable hooks (optional)

Hooks are disabled by default. To enable alerting:

```bash
# In .claude/settings.local.json (local-only, not version controlled)
{
  "plugins": {
    "ai-platform-ops": {
      "hooks": {
        "cost-alerts": true,
        "incident-alerts": true
      }
    }
  }
}
```

## Architecture

The plugin is organized as:

```
.claude/plugins/ai-platform-ops/
├── .claude-plugin/plugin.json    # Plugin metadata
├── skills/                       # Skill definitions
│   ├── cost-analysis/
│   ├── incident-triage/
│   ├── agent-monitoring/
│   ├── prompt-library/
│   └── model-evaluation/
├── hooks/                        # Hook configurations
│   └── hooks.json
├── .mcp.json                     # MCP server definitions
└── README.md                     # This file
```

Skills are **namespaced** under the plugin name to prevent conflicts when multiple plugins define similarly-named skills.

## Support

- **Documentation**: See the Port docs at https://docs.getport.io
- **Issues**: Report issues or request features at https://github.com/sagik-port/demo-skills-repo/issues
- **Contact**: platform-team@port.io

## License

MIT
