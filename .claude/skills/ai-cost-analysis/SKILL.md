---
name: ai-cost-analysis
description: Query and break down AI token spend by team, model, and use case. Use when asked about "AI costs", "token spend", "how much are we spending on AI", "cost by team", "cost by model", "which agents are most expensive", "show me spend for [team]", "AI budget", "token usage this month", "cost trend", "top spenders", or any request to understand or analyze AI infrastructure costs tracked in Port. Triggers on "cost", "spend", "tokens", "usage", "budget", "expensive".
tags: [ai, cost, tokens, spend, analytics, port]
---

# AI cost analysis

Query, slice, and summarize AI token spend from Port's cost tracking data.

## Step 1 — Determine scope

Ask (or infer from context):
- **Time range**: this week, this month, last 30 days, custom range. Default: current calendar month.
- **Dimension**: total, by team, by model, by use case, by agent. Default: total with a breakdown by team.
- **Threshold**: highlight anything above a cost threshold (optional).

## Step 2 — Fetch data

Call `list_entities` on the `ai_cost_entry` blueprint with filters:
- `date >= [start]` and `date <= [end]`
- Optionally filter by `team`, `model`, or `agent` if the user scoped the query

Each entity has:
- `date`
- `team`
- `model`
- `agent` (linked `ai_agent` entity, nullable)
- `input_tokens`
- `output_tokens`
- `cost_usd`

If `hasMoreEntities: true`, paginate until all entries for the period are loaded.

## Step 3 — Aggregate

Compute:
- Total cost and total tokens for the period
- Breakdown by the requested dimension (team, model, agent, use case)
- Month-over-month delta if prior month data is available
- Top 3 contributors in the chosen dimension

## Step 4 — Present

For a team breakdown:

```
AI spend: May 2026
──────────────────────────────────────────────
Total:          $4,820   (↑ 18% vs April)

By team:
  Platform        $2,100   44%   claude-sonnet-4-6
  AI Interfaces   $1,340   28%   claude-opus-4-7, gpt-4o
  Solutions         $980   20%   claude-haiku-4-5
  Other             $400    8%   mixed

Top agents by cost:
  pr-reviewer        $880
  ticket-classifier  $640
  cost-estimator     $210
```

For a model breakdown, swap the table to show cost and token counts per model with average cost per 1K tokens.

## Step 5 — Surfacing anomalies

Flag automatically (no need to ask):
- Any team or agent with month-over-month growth above 50%
- Any agent with cost per run above the `cost_per_run_p95` baseline stored in the `ai_agent` entity
- Any use of a high-cost model (e.g., `claude-opus-4-7`) for tasks tagged as `classification` or `routing` (suggest switching to a cheaper model)

## Output

Present in conversation. If the user asks for a report, write a markdown file to `outputs/ai-cost-[month]-[year].md`.
