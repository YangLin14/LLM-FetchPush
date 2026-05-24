# Mentor Guide

This guide helps mentors run the onboarding without turning it into a lecture.
The best use of this repo is paired debugging: let the learner drive, ask them
to predict outcomes before running commands, and use failures as discussion
points.

## Mentor Goals

By the end, the learner should be able to:

- Navigate the project structure without being told where every file is.
- Explain the FetchPush workspace and axis convention.
- Run grounding-only and policy-backed evaluations.
- Compare regex and LLM grounding behavior.
- Identify whether a failure is caused by parsing, prompting, policy rollout, or
  evaluation logic.
- Make a small, well-scoped contribution.

## Recommended Checkpoints

After Task 1, ask:

- What does "right" mean in this robot frame?
- Why do we output `[x, y, z]` instead of `[x, y]`?
- What is the workspace boundary?

After Task 3, ask:

- Which tiers should regex handle well?
- Which tiers should regex fail on by design?
- What is the difference between `parse_error`, `region_unknown`, and
  `unsupported_tier`?

After Task 5, ask:

- If the grounder predicts the correct goal but the cube does not reach it, which
  component failed?
- Why can a successful policy rollout still be an end-to-end failure?

After Task 7, ask:

- What behavior changed?
- What command proves it?
- What is the next highest-value improvement?

## Suggested Mini-Projects

Good first extensions:

- Add more T1 region phrases and tests through a local experiment file.
- Add a new regex-supported phrase family for T2 offsets.
- Improve prompt examples and compare zero-shot vs few-shot results.
- Add a small failure-analysis script that groups errors by tier and failure
  mode.
- Add a visualization helper that prints a simple top-down ASCII workspace map.
- Add a small curated instruction set for a team demo.

Avoid as first onboarding projects:

- Retraining the full policy.
- Replacing the RL algorithm.
- Changing the simulator XML.
- Building a full web UI.

Those are valid future projects, but they have more moving parts than a first
repo walkthrough needs.

## Review Rubric

A strong onboarding PR:

- Is small enough to review in one sitting.
- Includes the command output or result file path used for verification.
- Explains at least one failure case.
- Does not commit local secrets or large generated artifacts.
- Leaves existing research artifacts understandable.

A PR is not ready if it only changes code without showing how the learner tested
the behavior.
