---
name: ai-incident-triage
description: Triage AI-related production incidents using Port's service catalog and runbooks. Use when asked to "triage an AI incident", "an agent is down", "AI feature is broken", "help me debug this incident", "what's the blast radius", "who owns this service", "find the runbook for X", "AI is returning bad outputs in production", "incident involving [agent or model]", or any production issue where an AI component is involved. Triggers on "incident", "outage", "degraded", "down", "broken", "blast radius", "on-call", "triage".
tags: [ai, incidents, triage, on-call, port, reliability]
---

# AI incident triage

Walk through the triage process for a production incident involving an AI component registered in Port.

## Step 1 — Establish incident context

If the user didn't provide it, ask:
- What is the symptom? (wrong outputs, no outputs, errors, latency)
- Which service, agent, or feature is affected?
- When did it start?
- Is there an existing incident ticket (PagerDuty, Linear, Jira)?

## Step 2 — Identify the affected component

Search Port for the affected component:

| User says | Where to look |
|-----------|--------------|
| Service name | `list_entities` on `service`, `$title contains [name]` |
| Agent name | `list_entities` on `ai_agent`, `$title contains [name]` |
| Feature name | `list_entities` on `feature`, `$title contains [name]` |
| Unknown | Search across all three, show top 3 matches |

Pull from the entity:
- `owner`: the team responsible
- `on_call_slack`: Slack handle of the current on-call
- `runbook_url`: link to the runbook (if set)
- `dependencies`: linked services or agents this component depends on
- `model`: AI model in use (for `ai_agent` entities)

## Step 3 — Assess blast radius

List all entities that depend on the affected component:
- Other `service` or `ai_agent` entities with a `dependencies` relation pointing to this component
- Present as a list: "These services may also be affected: ..."

If the affected model (e.g., `claude-sonnet-4-6`) is used by multiple agents, list all of them.

## Step 4 — Surface the runbook

If `runbook_url` is set on the entity, fetch it and surface the relevant section based on the symptom type:

| Symptom | Runbook section to surface |
|---------|---------------------------|
| No outputs / silent failures | "Connectivity and timeout checks" |
| Wrong or degraded outputs | "Output quality degradation" |
| High latency | "Latency and quota" |
| Model errors (4xx/5xx from provider) | "Provider errors" |

If no runbook exists, load `references/default-runbook.md` and walk through the generic triage steps.

## Step 5 — Recommend next actions

Based on what was found:

1. **Notify**: paste the on-call Slack handle and suggest a draft message (use `internal-comms` skill if the user wants help writing it).
2. **Rollback**: if a recent deployment is the likely cause, link to the `service_deployment` entity and suggest triggering the rollback action in Port.
3. **Escalate**: if the issue is with the model provider, share the provider's status URL from `references/provider-status-urls.md`.
4. **Mitigate**: if a fallback model is configured on the `ai_agent` entity, suggest activating it via the `switch-fallback-model` Port action.

## Output

Walk through each step in conversation. Log a `triage_summary` note to the incident entity in Port if the user confirms.
