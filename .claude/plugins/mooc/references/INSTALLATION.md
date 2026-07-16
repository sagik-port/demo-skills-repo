# MOOC Plugin Installation Guide

## Prerequisites

- Claude Code with Port integration enabled
- Access to Port workspace (or sandbox)
- (Optional) Slack workspace for alerts and notifications

## Installation Steps

### 1. Clone plugin into `.claude/plugins/`

```bash
# Copy the mooc plugin folder to your local Claude Code config
cp -r mooc ~/.claude/plugins/
```

### 2. Configure Port Credentials

Add to `.claude/settings.json`:

```json
{
  "credentials": {
    "port": {
      "api_url": "https://api.getport.io",
      "api_token": "your-port-api-token-here",
      "region": "us"
    }
  },
  "plugins": {
    "mooc": {
      "enabled": true
    }
  }
}
```

### 3. (Optional) Enable Hooks

Add to `.claude/settings.local.json` (local-only config):

```json
{
  "plugins": {
    "mooc": {
      "hooks": {
        "cost-alerts": {
          "enabled": true,
          "targets": ["slack://your-cost-channel"]
        },
        "incident-alerts": {
          "enabled": true,
          "targets": ["pagerduty://your-schedule"]
        },
        "agent-drift": {
          "enabled": false
        },
        "prompt-audit": {
          "enabled": true,
          "targets": ["slack://your-audit-channel"]
        }
      }
    }
  }
}
```

### 4. Verify Installation

In Claude Code, type:
```
/ai-cost-analysis
```

If the skill loads and shows help, installation succeeded.

## Configuration Files

Key files to customize:

- `config/cost-alerts.json`: Spend thresholds and alert targets
- `config/incident-alerts.json`: Error/latency thresholds and escalation rules
- `mcps/port.json`: Port API endpoint and authentication

## Troubleshooting

**Skill not found**: Ensure `.claude/plugins/mooc/` is in the correct path.

**Port authentication fails**: Check credentials in settings.json and verify API token is valid.

**Hooks not triggering**: Hooks must be explicitly enabled in settings.local.json. Check hook is not disabled.

**Slack/PagerDuty messages not sending**: Verify webhook URLs in hook config files.

## Next Steps

1. Run `/ai-cost-analysis` to explore spend data
2. Run `/ai-incident-triage` to test incident routing
3. Enable cost-alerts hook to start receiving daily spend summaries
4. Connect additional observability tools (Datadog, New Relic) via MCPs
