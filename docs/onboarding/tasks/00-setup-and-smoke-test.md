# Task 0: Setup And Smoke Test

## Goal

Create a working Python environment and prove that the simulator stack can load.

## Why This Matters

Robot-learning projects fail early when the simulator, MuJoCo, or RL package
versions are mismatched. Before thinking about language grounding, first make
sure the robot environment can reset and step.

## Steps

1. Create a Python 3.11 environment.

   ```bash
   conda create -n llm-fetchpush python=3.11 -y
   conda activate llm-fetchpush
   ```

2. Install dependencies.

   ```bash
   python -m pip install --upgrade "pip<26" "setuptools<82" wheel
   python -m pip install -r requirements.txt
   ```

3. Run the FetchPush smoke test from the setup guide.

   ```bash
   python - <<'PY'
   import gymnasium as gym
   import gymnasium_robotics
   import mujoco

   gym.register_envs(gymnasium_robotics)
   env = gym.make("FetchPush-v4")
   obs, info = env.reset(seed=0)

   print("MuJoCo:", mujoco.__version__)
   print("Observation keys:", obs.keys())
   print("observation shape:", obs["observation"].shape)
   print("achieved_goal shape:", obs["achieved_goal"].shape)
   print("desired_goal shape:", obs["desired_goal"].shape)
   print("Action space:", env.action_space)

   for _ in range(10):
       obs, reward, terminated, truncated, info = env.step(env.action_space.sample())

   print("passed")
   env.close()
   PY
   ```

4. Run a grounding-only command that does not require the policy.

   ```bash
   python eval/harness.py --grounder regex --tier T0 T1 --skip-policy \
     --output results/onboarding_task0_regex_t0_t1.json
   ```

## Expected Result

You should see:

- `FetchPush-v4` loads without import errors.
- Observation keys include `observation`, `achieved_goal`, and `desired_goal`.
- The regex harness prints a results summary for T0 and T1.

## Deliverable

Add a note to your onboarding issue or PR with:

- Your Python version.
- Whether the smoke test passed.
- The path of your Task 0 output JSON.

## Common Problems

- If MuJoCo import fails, confirm that you are using the intended Python
  environment.
- If `FetchPush-v4` is not registered, confirm `gymnasium_robotics` is installed
  and `gym.register_envs(gymnasium_robotics)` ran.
- If policy rollout fails, use `--skip-policy` for this task and fix simulator
  setup before moving on.
