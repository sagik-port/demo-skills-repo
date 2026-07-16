---
description: Triage AI-related production incidents using Port's service catalog and runbooks. Use when asked about "incident", "outage", "degraded", "down", "broken", "blast radius", "what's wrong", "help me debug this incident", "find the runbook", or when an AI feature is experiencing issues in production.
tags: [ai, incident, production, triage, runbook, port]
---

# AI incident triage

Quickly diagnose AI-related production incidents and find the right response.

## Step 1 — Gather context

Ask or infer:
- **Affected service**: Which AI service is experiencing issues? (agent, inference API, orchestrator)
- **Symptoms**: What's the user observing? (errors, latency, timeouts, wrong outputs)
- **Scope**: How many users/requests affected? Single request? All users?
- **Timeline**: When did it start? Is it ongoing?

## Step 2 — Search Port service catalog

Use the Port API to:
1. Find the service in the catalog matching the affected system
2. Get the service owner(s) and on-call schedule
3. Retrieve linked runbooks for this service
4. Check recent incidents and status page

## Step 3 — Diagnose

Based on symptoms, check:
- Error rate and latency metrics (via Port's linked observability tools)
- Recent deployments or config changes
- Upstream dependencies (other services, external APIs)
- Resource utilization (compute, memory, database connections)

## Step 4 — Recommend actions

Present a structured response:

```
Incident Summary
────────────────
Service: pr-reviewer-agent
Status: CRITICAL
Owner: @ai-platform-team
On-call: @alice (until 2pm EST)

Likely cause: Timeout in upstream gpt-4o API (check status page)
Blast radius: ~15% of PR review requests failing

Runbooks
────────
→ [Recover inference API timeout](link)
→ [Escalate to upstream provider](link)
→ [Roll back recent deployment](link)

Next steps
──────────
1. Check https://status.openai.com for upstream issues
2. If upstream is up, page @alice to investigate recent changes
3. If needed, roll back to previous agent version (rollback runbook)
```

## Step 5 — Notify and track

- Notify the service owner and on-call
- Post incident summary to the incident-response Slack channel
- Create/link incident ticket in Port tracking system

## Output

Structured incident summary with owner, runbooks, and recommended actions. Post to conversation and incident channel.
