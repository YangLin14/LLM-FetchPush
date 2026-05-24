# Task 2: Read The Instruction Library

## Goal

Understand how instructions are represented and how the tier system increases
grounding difficulty.

## Files To Read

- `instructions/instructions.json`
- `docs/t4_annotation_guide.md`
- `eval/harness.py`

## Data Shape

Each instruction entry has fields like:

```json
{
  "id": "T1_001",
  "tier": "T1",
  "instruction": "push to the upper-left corner",
  "ground_truth_goal": [1.49, 0.90, 0.42],
  "requires_context": false,
  "context": null
}
```

Important fields:

- `id`: stable identifier used by scripts.
- `tier`: difficulty category.
- `instruction`: natural-language command.
- `ground_truth_goal`: expected target goal.
- `context`: extra state needed by relative or reference-object instructions.
- `tolerance_m`: optional scoring tolerance.

## Exercise

1. Find one example from each tier T0-T4.
2. For each example, answer:
   - What information is directly in the text?
   - What information comes from context?
   - What makes this tier harder than the previous one?
3. Create a local scratch file named `instructions/onboarding_scratch.json`.
   Do not commit it unless your mentor asks.
4. Copy three existing entries into that scratch file and edit the instruction
   text while keeping the same ground truth.

Example scratch shape:

```json
{
  "instructions": [
    {
      "id": "MY_T1_001",
      "tier": "T1",
      "instruction": "push the cube to the far left corner",
      "ground_truth_goal": [1.49, 0.90, 0.42],
      "requires_context": false,
      "context": null
    }
  ]
}
```

Run your scratch file:

```bash
python eval/harness.py --instructions instructions/onboarding_scratch.json \
  --grounder regex --skip-policy --output results/onboarding_task2_scratch.json
```

## Deliverable

Write down:

- Which edited instruction still worked?
- Which edited instruction failed?
- Was the failure expected from the regex rules?

## Hint

The regex baseline is intentionally narrow. A phrase that is obvious to a human
may still fail because the rule does not include that synonym.
