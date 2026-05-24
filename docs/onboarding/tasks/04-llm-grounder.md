# Task 4: LLM Grounding

## Goal

Run the LLM grounder, inspect prompt variants, and compare it against regex.

## Why This Matters

The LLM should help when instructions need interpretation beyond fixed parsing.
This task teaches you to treat LLM behavior as an evaluated component, not a
magic box.

## Setup

Create a local `.env`:

```bash
cp .env.example .env
```

Edit it:

```text
GEMINI_API_KEY=your_key_here
```

Never commit `.env`.

## Files To Read

- `grounding/grounder.py`
- `grounding/client.py`
- `grounding/prompts.py`
- `grounding/parser.py`
- `grounding/classifier.py`

## Inspect Prompts Without Calling The API

```bash
python grounding/grounder.py "push to the upper-left corner" --tier T1 \
  --variant zero-shot --show-prompt

python grounding/grounder.py "move it 5 cm to the right" --tier T2 \
  --cube-pos 1.34 0.75 0.42 --variant few-shot --show-prompt
```

## Run LLM Evaluations

Start with grounding only:

```bash
python eval/harness.py --grounder llm --tier T0 T1 \
  --variant zero-shot --skip-policy \
  --output results/onboarding_task4_llm_zero_shot_t0_t1.json
```

Compare prompt variants on a small tier set:

```bash
python eval/harness.py --grounder llm --tier T1 T2 \
  --variant few-shot --skip-policy \
  --output results/onboarding_task4_llm_few_shot_t1_t2.json

python eval/harness.py --grounder llm --tier T1 T2 \
  --variant cot --skip-policy \
  --output results/onboarding_task4_llm_cot_t1_t2.json
```

## Questions

- Did the LLM return valid JSON every time?
- Did the LLM use the robot-frame convention correctly?
- Which prompt variant produced the lowest grounding distance?
- Did chain-of-thought help, hurt, or mostly add cost?

## Deliverable

Create a small comparison table:

| Run | Tiers | Variant | Grounder Success | Notes |
| --- | --- | --- | --- | --- |
| Regex | T1-T2 | N/A | | |
| LLM | T1-T2 | zero-shot | | |
| LLM | T1-T2 | few-shot | | |
| LLM | T1-T2 | cot | | |

Use the JSON outputs or `scripts/summarize_results.py` to fill the table.
