# Task 5: Policy Rollout And Video

## Goal

Run the pretrained policy and record a short robot demo.

## Why This Matters

Grounding predicts a goal. The policy is the controller that tries to move the
cube there. These are separate failure points, and you need to see both.

## Files To Read

- `scripts/eval_policy_fetchpush.py`
- `scripts/record_rollout.py`
- `models/`

## Run A Fixed Goal

```bash
python scripts/eval_policy_fetchpush.py \
  --goal 1.49 0.90 0.42 --n-episodes 3 \
  --output results/onboarding_task5_fixed_goal.json
```

## Run A Grounded Instruction

```bash
python eval/harness.py --grounder regex --tier T1 --device cpu \
  --n-episodes 1 --output results/onboarding_task5_t1_policy.json
```

## Record A Video

```bash
python scripts/record_rollout.py --instruction-id T1_001 --grounder regex \
  --device cpu --output videos/onboarding_task5_t1_001_regex.mp4
```

Try a custom instruction:

```bash
python scripts/record_rollout.py \
  --instruction "push to the lower-right corner" --tier T1 --grounder regex \
  --device cpu --output videos/onboarding_task5_lower_right.mp4
```

## Questions

- What goal was passed to the policy?
- Did the cube reach the goal?
- If not, was the predicted goal wrong or did the policy fail to execute it?
- How does the final distance relate to success?

## Deliverable

Share:

- The command you used to record a video.
- The output path.
- One sentence describing what happened in the rollout.

Do not commit generated videos unless your mentor explicitly requests it.
