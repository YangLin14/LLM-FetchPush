# LLM-FetchPush

New-member onboarding lab for language-grounded robot learning.

This repository turns the original CSE 190 Talk-to-Robot project into a guided
learning track. New contributors start with a working FetchPush simulator,
learn how natural-language instructions become robot goals, compare a regex
baseline with an LLM grounder, and finish by shipping a small extension.

The project is intentionally small enough to complete in a few focused sessions,
but it touches the full robot-learning loop:

1. A simulated FetchPush-v4 manipulation task.
2. A coordinate frame and workspace definition.
3. An instruction library with increasingly difficult language tiers.
4. Deterministic grounding baselines.
5. LLM prompt variants.
6. Goal-conditioned SAC + HER policy rollout.
7. Evaluation, failure analysis, and a final mini-project.

## Who This Is For

Use this repo when onboarding someone who is new to robot learning, language
grounding, or this codebase. The expected learner knows basic Python and Git, but
does not need prior MuJoCo, Gymnasium-Robotics, or reinforcement-learning
experience.

## Learning Path

Start here:

- [Onboarding Overview](docs/onboarding/README.md)
- [Setup Guide](docs/setup.md)
- [Glossary](docs/onboarding/glossary.md)
- [Mentor Guide](docs/onboarding/mentor_guide.md)

Task sequence:

| Task | Topic | Main Output |
| --- | --- | --- |
| 0 | Environment setup | Passing FetchPush smoke test |
| 1 | Coordinate frame | Workspace sketch and coordinate predictions |
| 2 | Instruction tiers | New instructions added to a local experiment file |
| 3 | Regex grounding | Baseline run and failure notes |
| 4 | LLM grounding | Prompt-variant comparison |
| 5 | Policy rollout | One recorded robot demo |
| 6 | Evaluation | Summary table and failure analysis |
| 7 | Mini-project | Small extension, demo, and reflection |

Detailed task specs live in [`docs/onboarding/tasks/`](docs/onboarding/tasks).

## Quick Start

Create and activate a Python 3.11 environment:

```bash
conda create -n llm-fetchpush python=3.11 -y
conda activate llm-fetchpush
python -m pip install --upgrade "pip<26" "setuptools<82" wheel
python -m pip install -r requirements.txt
```

Run a lightweight grounding-only check first:

```bash
python eval/harness.py --grounder regex --tier T0 T1 --skip-policy \
  --output results/onboarding_regex_t0_t1.json
```

Run a policy rollout after the simulator dependencies are working:

```bash
python eval/harness.py --grounder regex --tier T1 --device cpu \
  --n-episodes 1 --output results/onboarding_regex_t1_policy.json
```

Record a short demo:

```bash
python scripts/record_rollout.py --instruction-id T1_001 --grounder regex \
  --device cpu --output videos/onboarding_t1_001_regex.mp4
```

For LLM runs, create a local `.env`:

```bash
cp .env.example .env
```

Then edit `.env`:

```text
GEMINI_API_KEY=your_key_here
```

Do not commit `.env`.

## Project Map

```text
baselines/              Regex grounding baseline
grounding/              Gemini LLM client, prompts, parsing, failure classifier
eval/                   Evaluation harness from instructions to policy rollout
instructions/           Instruction library and ground-truth goals
models/                 Small pretrained SAC + HER FetchPush checkpoints
scripts/                Training, rollout recording, result summarization
docs/onboarding/        New-member learning materials
docs/proposal/          Original project proposal context
docs/milestones/        Original milestone reports
results/                Example evaluation outputs
workspace.py            Shared coordinate frame and workspace constants
```

## What Learners Should Build

By the end, each new member should be able to:

- Explain the FetchPush coordinate frame and why language grounding outputs a
  3D goal.
- Run regex and LLM grounding evaluations.
- Interpret grounder success, policy success, and end-to-end success.
- Record a robot rollout video.
- Add or improve one small part of the system and explain the tradeoffs.

The final onboarding deliverable is a short pull request containing the learner's
mini-project plus a brief reflection. See
[Task 7](docs/onboarding/tasks/07-mini-project.md).

## Original Project Context

This repo is derived from a UCSD CSE 190 Spring 2026 project studying when
one-shot LLM language grounding is enough for goal-conditioned robotic
manipulation. The original pipeline compared a decoupled LLM grounding approach
against a regex baseline across instruction tiers from literal coordinates to
more abstract commands.
