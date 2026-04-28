# YYF Embodiment Scripts

This directory adds two wrapper scripts that keep the original RLinf scripts
unchanged while allowing Hydra overrides to be passed from the command line.

## Scripts

- `yyf_run_embodiment.sh`: training wrapper for `train_embodied_agent.py`.
- `yyf_eval_embodiment.sh`: evaluation wrapper for `eval_embodied_agent.py`.

Both scripts keep the same first two arguments as the original scripts:

```bash
bash examples/embodiment/yyf_run_embodiment.sh CONFIG_NAME ROBOT_PLATFORM HYDRA_OVERRIDE...
bash examples/embodiment/yyf_eval_embodiment.sh CONFIG_NAME ROBOT_PLATFORM HYDRA_OVERRIDE...
```

Arguments:

- `CONFIG_NAME`: config file name under `examples/embodiment/config/`, without `.yaml`.
- `ROBOT_PLATFORM`: robot platform value exported as `ROBOT_PLATFORM`, for example `LIBERO`.
- `HYDRA_OVERRIDE...`: any extra arguments from the third argument onward are passed to Hydra.

## Training Example

```bash
bash examples/embodiment/yyf_run_embodiment.sh \
  maniskill_ppo_openvlaoft_quickstart \
  LIBERO \
  runner.max_steps=10 \
  actor.global_batch_size=8 \
  rollout.rollout_batch_size=4
```

## Evaluation Example

```bash
bash examples/embodiment/yyf_eval_embodiment.sh \
  maniskill_ppo_openvlaoft_quickstart \
  LIBERO \
  runner.val_episodes=4 \
  env.eval.num_envs=2
```

## Notes

- The second argument is still required when passing Hydra overrides. If unsure, use `LIBERO`.
- Existing config values can be overridden with `key=value`.
- New Hydra keys usually need a leading `+`, for example:

```bash
bash examples/embodiment/yyf_run_embodiment.sh \
  maniskill_ppo_openvlaoft_quickstart \
  LIBERO \
  +debug_note=yyf_test
```

- The scripts still set `runner.logger.log_path` automatically to a timestamped directory under `logs/`.
- If the same key is passed again in `HYDRA_OVERRIDE...`, the later command-line value is expected to take precedence.
