---
name: ai-model-evaluation
description: Run structured evals on model outputs and log results to Port. Use when asked to "run an eval", "evaluate this prompt", "compare model outputs", "test prompt X against eval set Y", "log eval results", "how did the model do", "baseline this prompt", "regression test my agent", "did the model improve", or any request to measure, compare, or track the quality of AI model output. Triggers on "eval", "evaluation", "benchmark", "model comparison", "prompt regression", "output quality".
tags: [ai, evals, evaluation, models, quality, port]
---

# AI model evaluation

Run evals against a prompt or agent, score the outputs, and log results to Port.

## Step 1 — Determine eval mode

| Mode | Trigger |
|------|---------|
| **Run eval** | User wants to test a prompt against a dataset now |
| **Log results** | User has results and wants to record them in Port |
| **Compare runs** | User wants to diff two eval runs |
| **Fetch history** | User asks how a prompt or agent performed over time |

## Step 2 — Run eval

Ask for:
- **Prompt or agent**: name or paste the prompt body. If a name, resolve via `ai-prompt-library` skill.
- **Eval dataset**: name of the `eval_dataset` entity in Port, or ask the user to paste test cases inline.
- **Model(s)**: one or more models to test (e.g., `claude-sonnet-4-6`, `gpt-4o`). Default: the model family set on the prompt template.
- **Scoring method**: `exact-match`, `llm-judge`, `human`, or `regex`. Default: `llm-judge`.

For `llm-judge` scoring, load the judge prompt from `references/judge-prompt.md` and apply it to each output.

Run through each test case. For each:
1. Send the prompt + test case input to the model via the appropriate API or tool.
2. Score the output using the chosen method.
3. Record: input, expected output, actual output, score (0-1), pass/fail.

## Step 3 — Summarize results

```
Eval run: [prompt name] vs [dataset name]
Model:    [model]
Date:     [today]

Pass rate:  87% (26/30)
Avg score:  0.84
Regressions vs last run: 2

Failed cases:
  #4  — expected: "escalate", got: "resolve"
  #17 — expected: "low priority", got: "medium priority"
```

## Step 4 — Log to Port

Call `upsert_entity` on the `eval_run` blueprint:
- `prompt_template`: linked entity
- `eval_dataset`: linked entity
- `model`: model identifier string
- `pass_rate`: float (0-1)
- `avg_score`: float (0-1)
- `run_date`: today's date
- `regression_count`: number of cases that regressed vs previous run
- `scorer`: scoring method used
- `notes`: any context the user wants to add

After logging: "Saved eval run. Pass rate: [X]%. [N] regression(s) vs previous run."

## Step 5 — Compare runs (optional)

If the user asks to compare, fetch the two `eval_run` entities and diff:
- Pass rate delta
- Avg score delta
- Cases that flipped from pass to fail (or fail to pass)

Present as a compact diff table.

## Output

Summary in conversation. Full case-by-case breakdown only if the user asks.
