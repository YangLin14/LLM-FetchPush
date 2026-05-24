# Task 6: Evaluation And Failure Analysis

## Goal

Turn raw evaluation JSON into a short analysis that separates grounding failures
from policy failures.

## Why This Matters

Robot-learning results are easy to overclaim. This task forces you to explain
what succeeded, what failed, and where the failure came from.

## Run Evaluations

Regex grounding only:

```bash
python eval/harness.py --grounder regex --tier T0 T1 T2 --skip-policy \
  --output results/onboarding_task6_regex_grounding.json
```

Regex with policy:

```bash
python eval/harness.py --grounder regex --tier T0 T1 T2 --device cpu \
  --n-episodes 1 --output results/onboarding_task6_regex_policy.json
```

Optional LLM run:

```bash
python eval/harness.py --grounder llm --tier T0 T1 T2 \
  --variant few-shot --skip-policy \
  --output results/onboarding_task6_llm_few_shot_grounding.json
```

Summarize:

```bash
python scripts/summarize_results.py \
  results/onboarding_task6_regex_grounding.json \
  results/onboarding_task6_regex_policy.json
```

If you also ran the optional LLM command, include that output file too.

## Analysis Template

Use this structure:

```text
Question:
Which grounder and tiers did I evaluate?

Result:
Grounder success:
Policy success:
End-to-end success:

Failure analysis:
1. One grounding failure:
2. One policy failure:
3. One surprising result:

Next experiment:
```

## Concepts To Explain

- A high grounder success rate does not guarantee high policy success.
- A policy can succeed at reaching the wrong goal.
- End-to-end success should be judged against the instruction's intended goal,
  not only the grounder's predicted goal.
- Failure modes are useful only if they point to a next action.

## Deliverable

Add a short Markdown analysis to your PR description or to a local file named
`docs/onboarding/my_task6_analysis.md` if your mentor wants the analysis
committed.
