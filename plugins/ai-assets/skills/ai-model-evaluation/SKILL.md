---
description: Run structured evaluations on model outputs and log results to Port. Use when asked to "run evals", "evaluate model output", "score this output", "benchmark models", "compare agents", "test this prompt", "log eval results", or any request to measure and record AI model or agent quality.
tags: [ai, evaluation, testing, evals, quality, benchmarking, port]
---

# AI model evaluation

Run structured evaluations on model outputs and track results over time.

## Step 1 — Define the evaluation

Ask or infer:
- **What to evaluate**: Model output, agent response, prompt quality?
- **Evaluation type**: Correctness, safety, helpfulness, latency, cost, or custom dimension?
- **Test data**: How many samples? From which use case or time period?
- **Baseline**: Compare against a prior version or expected quality threshold?

## Step 2 — Prepare test cases

Gather test data:
- **Inputs**: Representative user queries, edge cases, adversarial examples
- **Expected outputs**: Ground truth or reference answers (if available)
- **Metadata**: Use case, difficulty, category, priority

Example structure:
```json
{
  "test_id": "eval-2025-12-20-pr-reviewer",
  "model": "claude-opus-4-8",
  "samples": [
    {
      "input": "Review this code for security issues...",
      "expected": "Identify SQL injection vulnerability in line 42",
      "category": "security"
    },
    ...
  ]
}
```

## Step 3 — Run evaluation

Execute the test:
1. Generate model outputs for each input
2. Score each output against evaluation criteria
3. Aggregate scores by dimension and category

Scoring approach:
- **Automated scoring**: Regex, keyword matching, semantic similarity (BLEU, ROUGE)
- **Model-based scoring**: Use a reference model to judge quality (correctness, helpfulness, safety)
- **Manual scoring**: For high-stakes evals, human review (mark flagged outputs for team review)

## Step 4 — Analyze results

Compute:
- **Overall score**: Average across all samples
- **Per-category breakdown**: Scores sliced by use case, difficulty, etc.
- **Comparison**: vs. baseline model, vs. prior run, vs. benchmark
- **Failures**: Categorize failures (hallucination, out-of-scope, format error, etc.)

Example output:

```
Evaluation Results: claude-opus-4-8 on PR-reviewer
──────────────────────────────────────────────────

Overall Score: 87.3 / 100

Breakdown by category:
  Security issues: 92/100 (↑ 5% vs claude-sonnet-5)
  Code style: 81/100 (↓ 3% vs claude-sonnet-5)
  Performance: 85/100 (→ same as sonnet)

Failures (3 / 100 samples):
  ❌ False negative in SQL injection detection
  ❌ Missed format string vulnerability
  ✓ Correctly identified race condition (hard case)

Latency: 2.3s p50, 4.1s p99
Cost per eval: $0.012
```

## Step 5 — Log and track results

Save evaluation result to Port:
1. Create `ai_eval_result` entity
2. Link to model/agent/prompt being tested
3. Record: dimensions, scores, failures, metadata
4. Track over time for regression detection

Regression detection:
- Alert if score drops >5% from prior run
- Flag if new failure types appear
- Notify agent/prompt owner

## Output

Evaluation report with per-dimension scores, failure analysis, and comparison to baseline. Save to Port for historical tracking.
