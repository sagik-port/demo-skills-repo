---
name: ai-agent-monitoring
description: Surface health, drift, and usage signals for deployed AI agents in Port. Use when asked about agent status, agent errors, "is my agent healthy", "which agents are failing", "show me agent activity", "agent drift", "agent usage", "check my agent", "what's wrong with agent X", or any question about the runtime state of an AI agent registered in Port. Does NOT trigger for creating new agents or editing agent configuration.
tags: [ai, agents, monitoring, health, port]
---

# AI agent monitoring

Fetch and summarize the health, drift, and usage state of AI agents registered in Port.

## Step 1 — Resolve which agent(s) to check

| Input | Resolution |
|-------|-----------|
| Explicit agent name | Search Port: `list_entities` on `ai_agent`, `$title contains [name]` |
| "all my agents" | `list_entities` on `ai_agent`, filter by `owner = current user` |
| "failing agents" | `list_entities` on `ai_agent`, filter by `status = error or degraded` |
| No input | Ask: "Which agent, or do you want a summary of all?" |

## Step 2 — Fetch agent state

For each resolved agent, call `list_entities` on the `ai_agent` blueprint and pull:

- `status`: `healthy`, `degraded`, `error`, `unknown`
- `last_run_at`: timestamp of last invocation
- `error_rate_7d`: percentage of failed runs over the past 7 days
- `model`: the model the agent is configured to use
- `owner`: team or individual responsible
- `drift_detected`: boolean flag set by the monitoring integration

If `drift_detected = true`, also fetch the `ai_agent_drift_event` entities linked to this agent, sorted by `detected_at desc`, limit 5.

## Step 3 — Summarize

Present a concise table for multiple agents:

```
Agent             Status      Error rate   Last run         Drift
─────────────────────────────────────────────────────────────────
ticket-classifier  healthy     0.8%         2 hours ago      no
pr-reviewer        degraded    12.3%        14 minutes ago   yes
cost-estimator     error       100%         3 days ago       no
```

For a single agent, go deeper: include the 5 most recent drift events (what changed, when, detected by which integration) and the last 3 error messages from `ai_agent_run` entities.

## Step 4 — Surface recommended actions

| Condition | Recommendation |
|-----------|---------------|
| `status = error` for more than 24 hours | Link to the runbook in `references/runbooks.md` |
| `error_rate_7d > 10%` | Suggest reviewing the agent's prompt configuration |
| `drift_detected = true` | Show the delta and ask if the user wants to open a Port action to rollback |
| `last_run_at` older than 7 days | Flag as potentially stale, ask if the agent is still needed |

## Output

Present everything in conversation. No file output unless the user asks for a report.
