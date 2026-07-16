# MOOC Hooks

Automated triggers bundled with the MOOC plugin. Hooks execute on events without explicit user invocation.

## Available Hooks

### Cost Monitoring
- **Event**: Daily cost threshold check
- **Trigger**: Team or agent spend exceeds configured baseline
- **Action**: Alert via Slack, email, or PagerDuty
- **Config**: `cost-alerts.json`

### Incident Detection
- **Event**: Production incident detected (error spike, latency, availability)
- **Trigger**: Metric crosses alert threshold
- **Action**: Auto-triage and notify on-call
- **Config**: `incident-alerts.json`

### Agent Drift Monitoring
- **Event**: Scheduled drift analysis (daily/weekly)
- **Trigger**: Agent behavior deviates from baseline
- **Action**: Log finding and notify maintainer
- **Config**: `agent-drift.json`

### Prompt Audit
- **Event**: Prompt template created or updated
- **Trigger**: New version deployed to production
- **Action**: Log change, tag with team and date
- **Config**: `prompt-audit.json`

## Structure

Each hook config contains:
- Event trigger definition
- Condition/threshold
- Action target (Slack channel, email, webhook)
- Enabled/disabled flag

## Enabling Hooks

Hooks are DISABLED by default. Enable in `.claude/settings.local.json`:

```json
{
  "plugins": {
    "mooc": {
      "hooks": {
        "cost-alerts": { "enabled": true, "targets": ["slack://cost-watchers"] },
        "incident-alerts": { "enabled": true, "targets": ["pagerduty://platform"] },
        "agent-drift": { "enabled": false },
        "prompt-audit": { "enabled": true, "targets": ["slack://audit-log"] }
      }
    }
  }
}
```

Hooks inherit the parent plugin's MCP and credential context.
