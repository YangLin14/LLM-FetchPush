# Task 3: Regex Grounding Baseline

## Goal

Learn the deterministic baseline and understand why it is useful even when the
project includes an LLM.

## Why This Matters

The regex grounder gives you a control condition. If a simple rule solves a
tier, the LLM does not deserve credit for being smart there. If regex fails on a
tier by design, that reveals where language understanding or context handling
becomes necessary.

## Files To Read

- `baselines/regex_grounder.py`
- `workspace.py`
- `eval/harness.py`

## Run The Baseline

Grounding only:

```bash
python eval/harness.py --grounder regex --tier T0 T1 T2 --skip-policy \
  --output results/onboarding_task3_regex_t0_t2_grounding.json
```

With one policy episode per instruction:

```bash
python eval/harness.py --grounder regex --tier T0 T1 T2 --device cpu \
  --n-episodes 1 --output results/onboarding_task3_regex_t0_t2_policy.json
```

Unsupported tiers:

```bash
python eval/harness.py --grounder regex --tier T3 T4 --skip-policy \
  --output results/onboarding_task3_regex_t3_t4.json
```

## Questions

- Which tiers have high regex grounding success?
- What failure mode appears for T3/T4?
- Why is that failure mode a feature, not a bug?
- In T2, why does the harness reset the environment and update the live cube
  position before scoring?

## Optional Code Exercise

Add support for one new phrase family in a local branch. Examples:

- `move it five centimeters right`
- `shift right by 5 cm`
- `push it toward the far edge`

Keep the change small. Run the scratch instruction file from Task 2 before and
after your edit.

## Deliverable

Write a short failure analysis:

```text
Command:
Result:
One success case:
One failure case:
Why the failure happened:
```
