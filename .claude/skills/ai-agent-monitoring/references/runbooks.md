# Agent runbooks

## Agent in error state

1. Check `ai_agent_run` entities for the last failure. Read the `error_message` property.
2. Common causes:
   - Model endpoint timeout: check the model provider's status page.
   - Token limit exceeded: the agent's context window is being saturated. Reduce input chunking or switch to a larger context model.
   - Tool call failure: a downstream MCP server or API returned a non-200. Check the `tool_call_log` relation on the run entity.
3. Once root cause is identified, use the `run_action` Port action `restart-agent` to trigger a fresh run.
4. If error persists after two restarts, escalate to the agent owner via Slack.

## Drift detected

Drift means the agent's behavior deviated from its baseline eval set. Possible causes:
- Model update by the provider (check `model_version` on the drift event)
- Prompt template changed without a corresponding eval run
- Input distribution shift (new entity types, schema changes)

Resolution path:
1. Review the drift event: which eval cases regressed?
2. If model version changed, check the provider changelog.
3. Run `ai-model-evaluation` skill to re-baseline.
4. If the drift is acceptable, clear the flag via the `acknowledge-drift` Port action.

## High error rate (> 10%)

Pull the last 20 `ai_agent_run` entities and group failures by `error_type`. The top error type is almost always the fix target. Fix that one first before investigating others.
