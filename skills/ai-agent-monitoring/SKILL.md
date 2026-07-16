---
description: Surface health, drift, and usage signals for deployed AI agents in Port. Use when asked about "agent status", "agent errors", "is my agent healthy", "which agents are failing", "show me agent activity", "agent drift", "agent usage", "check my agent", "what's wrong with agent X", or any question about the runtime state of an AI agent registered in Port.
tags: [ai, agent, monitoring, health, drift, port]
---

# AI agent monitoring

Monitor health, performance, and behavioral drift for deployed AI agents.

## Step 1 — Scope the query

Ask or infer:
- **Which agents**: Specific agent, team, or all? Default: all active agents.
- **Which signals**: Health (availability), performance (latency, errors), drift (behavior changes), usage (request volume)
- **Time window**: Last hour, day, week? Default: last 24 hours.
- **Alert threshold**: Only show agents with issues above a certain severity?

## Step 2 — Fetch agent data from Port

Use Port API to:
1. List `ai_agent` entities matching the filter
2. Get each agent's metadata (owner, tags, baseline metrics)
3. Retrieve recent signal data: errors, latency, throughput, output quality

Signal data schema:
- `error_rate` — % of requests with errors
- `p99_latency_ms` — 99th percentile response time
- `throughput_rps` — requests per second
- `output_quality_score` — 0-100 quality rating (if model-scored)
- `behavior_drift_score` — deviation from baseline (0 = baseline, >50 = significant drift)

## Step 3 — Analyze health

For each agent, compute:
- **Health status**: healthy (error < 2%), degraded (2-5%), unhealthy (>5%)
- **Performance trend**: improving, stable, declining
- **Drift detected**: yes/no + magnitude if yes
- **SLA compliance**: on-track vs at-risk vs breached

## Step 4 — Present findings

Example output:

```
Agent Health Report (last 24 hours)
───────────────────────────────────

🔴 pr-reviewer [degraded]
   Owner: @ai-platform-team
   Error rate: 8.2% (baseline: 1.2%) ⚠️
   P99 latency: 4.2s (baseline: 2.1s) ⚠️
   Throughput: 42 req/s (stable)
   Behavior drift: 23% (normal variation)
   Action: Investigate high error rate; check upstream GPT-4 availability

🟡 ticket-classifier [healthy]
   Owner: @ai-infra
   Error rate: 1.1% (on-baseline)
   P99 latency: 850ms (on-baseline)
   Throughput: 120 req/s (baseline: 130 req/s)
   Behavior drift: 12% (normal)
   Note: Slight throughput dip; investigate if intentional

🟢 email-summarizer [healthy]
   Owner: @productivity
   Error rate: 0.3% (on-baseline)
   P99 latency: 310ms (on-baseline)
   Throughput: 95 req/s (baseline: 98 req/s)
   Behavior drift: 3% (minimal)
   Status: All signals nominal
```

## Step 5 — Recommend actions

For each agent with issues:
- Link to runbook for that agent
- Suggest escalation (notify owner, page on-call)
- List recent deployments or config changes

## Output

Health report with per-agent status, metrics, trends, and recommended actions.
