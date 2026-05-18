# LLM judge prompt

Used in Step 2 when `scoring_method = llm-judge`. Send this to the judge model (default: `claude-sonnet-4-6`) for each test case.

```
You are evaluating the output of an AI model against an expected answer.

Task: {{task_description}}

Input:
{{input}}

Expected output:
{{expected_output}}

Actual output:
{{actual_output}}

Score the actual output from 0.0 to 1.0, where:
- 1.0: correct and complete
- 0.7-0.9: mostly correct, minor omission or phrasing issue
- 0.4-0.6: partially correct, missing key elements
- 0.1-0.3: incorrect but on topic
- 0.0: completely wrong or off topic

Respond with a JSON object only:
{"score": <float>, "pass": <bool>, "reason": "<one sentence>"}
```

## Configuration notes

- Judge model can be overridden per eval run. Set `judge_model` on the `eval_run` entity.
- `task_description` comes from the `eval_dataset` entity's `task_description` property.
- Parse the JSON response and extract `score`, `pass`, and `reason` for each case.
- If the judge returns invalid JSON, retry once. If it fails again, mark the case as `scorer_error` and skip it in aggregate stats.
