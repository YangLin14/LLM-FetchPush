# Task 7: Mini-Project

## Goal

Make one small contribution that shows you understand the pipeline.

## Choose One

Pick exactly one option unless your mentor asks for more.

### Option A: Add Instruction Coverage

Add a small set of new instructions and evaluate them.

Good scope:

- 5-10 new T1 or T2 instructions.
- A short note explaining expected goals.
- One grounding-only evaluation output.

Avoid:

- Large generated datasets.
- Ambiguous phrasing without ground truth.

### Option B: Improve Regex Grounding

Add one phrase family to `baselines/regex_grounder.py`.

Good scope:

- One new regex rule.
- One scratch instruction file or small test command showing before/after
  behavior.
- Updated failure notes.

Avoid:

- Trying to solve all natural language with regex.

### Option C: Improve Prompting

Modify or add a prompt variant in `grounding/prompts.py`.

Good scope:

- One prompt change.
- A comparison against an existing variant.
- Notes on cost, validity, and grounding distance.

Avoid:

- Judging by one lucky example.

### Option D: Add Analysis Tooling

Write a small helper script that makes results easier to inspect.

Good scope:

- Group failures by tier and failure mode.
- Print worst grounding-distance examples.
- Export a compact Markdown table.

Avoid:

- Replacing the existing harness.

### Option E: Make A Demo Scenario

Create a short scripted demo that records one or more rollouts.

Good scope:

- 2-3 commands or a small script.
- Clear output names.
- A note explaining what the viewer should notice.

Avoid:

- Committing large videos by default.

## Pull Request Checklist

Your PR should include:

- Summary of the mini-project.
- Files changed.
- Commands run.
- Result path or table.
- One failure case.
- One next-step idea.

## Reflection Prompt

Answer these in the PR:

1. What did I expect to happen?
2. What actually happened?
3. Which component was most responsible for the result?
4. What would I try next with one more day?

## Definition Of Done

The task is done when a mentor can read your PR and understand:

- What changed.
- Why it matters.
- How it was tested.
- What the limitation is.
