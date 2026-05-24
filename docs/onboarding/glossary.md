# Glossary

## FetchPush-v4

A Gymnasium-Robotics MuJoCo environment where a robot gripper pushes a cube on a
table toward a target goal. This project uses `FetchPush-v4`.

## Goal

The 3D point `[x, y, z]` that the cube should reach. Human instructions often
sound 2D, but the environment expects a 3D `desired_goal`.

## Grounding

The process of converting language into a concrete goal. Example:

```text
"push to the upper-left corner" -> [1.49, 0.90, 0.42]
```

## Grounder

The component that performs grounding. This repo has:

- `baselines/regex_grounder.py`: deterministic rules for T0-T2.
- `grounding/grounder.py`: LLM-backed grounding through Gemini.

## Instruction Tier

A difficulty level for language commands:

- `T0`: literal coordinates.
- `T1`: named workspace regions.
- `T2`: relative offsets from the cube.
- `T3`: reference-object language.
- `T4`: abstract or human-annotated intent language.

## Policy

The robot controller that chooses actions in the simulator. This repo includes a
small pretrained SAC + HER policy checkpoint in `models/`.

## SAC

Soft Actor-Critic, a reinforcement-learning algorithm for continuous control.

## HER

Hindsight Experience Replay, a replay-buffer strategy that helps goal-conditioned
robot learning by relabeling failed attempts as useful training examples.

## Grounder Success

Whether the predicted goal is close enough to the instruction's ground-truth
goal.

## Policy Success

Whether the policy reached the goal it was given.

## End-To-End Success

Whether the full pipeline caused the cube to end near the instruction's intended
ground-truth goal. This can fail because the grounder was wrong, the policy was
weak, or both.
