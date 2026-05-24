# Task 1: Understand The Workspace

## Goal

Learn the coordinate frame used by FetchPush and predict goals before running
code.

## Why This Matters

Language grounding is only meaningful if everyone agrees on the coordinate
system. In this project, "right" is not a UI direction; it is defined in the
robot frame.

## Files To Read

- `workspace.py`
- `grounding/prompts.py`
- The `T1` entries in `instructions/instructions.json`

## Key Facts

- Goals are `[x, y, z]`.
- `z = 0.42` meters because the cube sits on the table.
- `+x` is forward, away from the robot base.
- `+y` is the robot's left.
- "right" means negative `y`.
- "upper" or "top" means larger `x`.

## Exercise

Before running any command, write predicted goals for:

| Instruction | Your Prediction |
| --- | --- |
| `push to the upper-left corner` | `[?, ?, ?]` |
| `push to the lower-right corner` | `[?, ?, ?]` |
| `push to the center` | `[?, ?, ?]` |
| `move it 5 cm to the right` from cube `[1.34, 0.75, 0.42]` | `[?, ?, ?]` |

Then check yourself:

```bash
python baselines/regex_grounder.py "push to the upper-left corner" --tier T1
python baselines/regex_grounder.py "push to the lower-right corner" --tier T1
python baselines/regex_grounder.py "push to the center" --tier T1
python baselines/regex_grounder.py "move it 5 cm to the right" --tier T2 \
  --cube-pos 1.34 0.75 0.42
```

## Deliverable

Write a short explanation:

- What are `x_min`, `x_max`, `y_min`, and `y_max`?
- Why does "upper-left" map to `(x_max, y_max)`?
- Which direction changes when the instruction says "right"?

## Stretch Question

If a user stands on the opposite side of the table from the robot, should
"left" still mean `+y`? Explain why the system needs one convention even when
humans may imagine different viewpoints.
