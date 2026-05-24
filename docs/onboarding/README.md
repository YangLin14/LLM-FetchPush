# Onboarding Overview

Welcome to LLM-FetchPush. This onboarding is a hands-on path through a small
language-grounded robot-learning stack. You will run the simulator, inspect the
coordinate frame, ground natural-language commands into robot goals, evaluate a
policy, and finish with a small extension.

The purpose is not to memorize every file. The purpose is to build a useful
mental model of the system:

```text
human instruction
    -> grounder predicts [x, y, z]
    -> FetchPush policy tries to move the cube there
    -> evaluator scores grounding, policy rollout, and end-to-end result
```

## Suggested Schedule

| Session | Tasks | Time |
| --- | --- | --- |
| 1 | Task 0, Task 1 | 60-90 min |
| 2 | Task 2, Task 3 | 60-90 min |
| 3 | Task 4, Task 5 | 60-120 min |
| 4 | Task 6, Task 7 | 90-180 min |

Move faster if you already know the tools. Slow down on Task 1 if robot
coordinate frames are new to you; a wrong coordinate convention will make the
rest of the project confusing.

## Rules Of The Road

- Keep your onboarding work on a branch.
- Prefer small commits after each task.
- Do not commit `.env`, `videos/`, `runs/`, `checkpoints/`, or local notebooks
  unless a mentor asks for them.
- When you change behavior, run at least one command that proves the change.
- Write down failed attempts. For robotics and LLM work, failure cases are data.

## Task List

1. [Task 0: Setup And Smoke Test](tasks/00-setup-and-smoke-test.md)
2. [Task 1: Understand The Workspace](tasks/01-workspace-and-coordinate-frame.md)
3. [Task 2: Read The Instruction Library](tasks/02-instruction-library.md)
4. [Task 3: Regex Grounding Baseline](tasks/03-regex-grounder.md)
5. [Task 4: LLM Grounding](tasks/04-llm-grounder.md)
6. [Task 5: Policy Rollout And Video](tasks/05-policy-rollout-and-video.md)
7. [Task 6: Evaluation And Failure Analysis](tasks/06-evaluation-and-analysis.md)
8. [Task 7: Mini-Project](tasks/07-mini-project.md)

## Expected Final Deliverable

Open a pull request with:

- A short summary of what you changed or analyzed.
- The commands you ran.
- One result table or screenshot/video link if applicable.
- A short reflection covering what worked, what failed, and what you would try
  next.

Use the onboarding issue template in `.github/ISSUE_TEMPLATE/onboarding_task.md`
if your team tracks onboarding as GitHub issues.
