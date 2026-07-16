---
name: mooc
description: MOOC (Modular, Orchestrated Operations Center) plugin for AI platform operations. Provides integrated skills, MCP connections, and automation hooks for managing AI agents, cost tracking, incident response, and prompt libraries at scale.
category: platform
version: 1.0.0
tags: [ai, operations, platform, orchestration, mooc]
maintainer: platform-team
---

# MOOC Plugin

The Modular, Orchestrated Operations Center (MOOC) plugin bundles AI platform operational tools into a cohesive system for managing agents, costs, incidents, and prompts.

## Overview

MOOC integrates:
- **Skills**: Operational workflows (cost analysis, incident triage, agent monitoring, prompt management)
- **MCPs**: Connections to Port, observability systems, and external platforms
- **Hooks**: Automated triggers for cost alerts, incident detection, and agent drift monitoring

## What's included

### Skills
- `ai-cost-analysis`: Token spend analysis by team, model, and agent
- `ai-incident-triage`: Production incident diagnosis and runbook lookup
- `ai-agent-monitoring`: Health, drift, and usage signal monitoring
- `ai-prompt-library`: Prompt template versioning and search
- `ai-model-evaluation`: Structured output eval and logging

### MCPs
- Port IO: Service catalog, entity queries, workflow triggers
- Observability: Metrics, logs, traces for AI agents

### Hooks
- Cost thresholds: Alert when team or agent spend exceeds baseline
- Incident detection: Auto-triage critical production events
- Agent drift: Notify when behavior deviates from expected baseline

## Installation

1. Clone or import this plugin into `.claude/plugins/mooc/`
2. Configure Port credentials in `.claude/settings.json`
3. (Optional) Enable hooks in `hooks/` by adding to `settings.local.json`

## Usage

All MOOC skills and hooks are available immediately. Invoke them directly:

```bash
/ai-cost-analysis
/ai-incident-triage
/ai-agent-monitoring
/ai-prompt-library
/ai-model-evaluation
```

## Configuration

See `config/` for:
- Cost thresholds
- Alert targets (Slack, email, PagerDuty)
- Incident routing rules
- MCP endpoint overrides

## Support

Contact: platform-team@port.io
Issues: [Port internal tracker]
