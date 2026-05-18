# Default AI incident runbook

Use this when no service-specific runbook is set on the Port entity.

## 1. Connectivity and timeout checks

- Confirm the model provider endpoint is reachable. Check the provider's status page (see `provider-status-urls.md`).
- Check the agent's API key is valid and has quota remaining. Look for `401` or `429` errors in the run log.
- Verify the agent's host service is running and healthy (check Port's `status` property on the parent `service` entity).

## 2. Output quality degradation

- Pull the last 10 `ai_agent_run` entities. Compare `output` values against expected behavior.
- Check if the prompt template was recently updated. Look at `prompt_template` version history.
- Check if the model version changed on the provider side. Compare `model_version` on recent vs older runs.
- If outputs degraded after a model provider update, run `ai-model-evaluation` skill to quantify the regression.

## 3. Latency and quota

- Pull P95 latency from the `ai_agent` entity's `latency_p95_ms` property. Compare against current run times.
- If latency spiked, check whether input token count increased (context stuffing, schema changes in upstream data).
- Check the provider's rate limit headers in recent run logs.
- If quota is the bottleneck: reduce concurrency on the agent or request a quota increase from the provider.

## 4. Provider errors (4xx / 5xx)

| Error code | Likely cause | Action |
|------------|-------------|--------|
| 400 | Malformed request or invalid parameters | Check prompt for unsupported tokens or control characters |
| 401 | Invalid or expired API key | Rotate the key via secret management |
| 429 | Rate limit exceeded | Implement exponential backoff or switch to fallback model |
| 500/503 | Provider-side outage | Check status page; activate fallback model if available |

## 5. Escalation criteria

Escalate to the AI platform team if:
- The incident affects more than 3 downstream services.
- The fallback model is also failing.
- The issue has been ongoing for more than 30 minutes without a clear root cause.
