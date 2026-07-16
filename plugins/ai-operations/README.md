# AI Operations Plugin

Operational and monitoring toolkit for managing AI infrastructure in production. Focus on reactive workflows: incident response, cost monitoring, and agent health.

## Skills

- `/ai-operations:ai-cost-analysis` — Query and break down AI token spend by team, model, and use case
- `/ai-operations:ai-incident-triage` — Diagnose and triage production incidents; find runbooks and owners
- `/ai-operations:ai-agent-monitoring` — Monitor agent health, performance, and behavioral drift

## Installation

```bash
claude plugin install ai-operations
```

Or load locally:
```bash
claude --plugin-dir ./
```

## Use Cases

- **Cost Optimization**: Track spending trends and identify cost drivers
- **Incident Response**: Quick diagnosis and escalation of production issues
- **Health Monitoring**: Real-time visibility into agent status and performance
- **SLA Compliance**: Monitor uptime and performance baselines

## Configuration

Requires Port API credentials in `.claude/settings.json`:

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

## License

MIT
