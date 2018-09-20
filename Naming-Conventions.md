* Checkpoints: Saved by `train()` in `run_experiment.py` in `[base_dir]/checkpoints/[experiment_name]/[filler_type]/[model_name]/trial[trial_num]/`.
* Results: Saved by `train()` in `run_experiment.py` in `[base_dir]/results/[experiment_name]/[filler_type]/`.
  * Result Analysis: Saved by `test()` in `run_experiment.py` in `[base_dir]/results/[experiment_name]/[filler_type]/predictions/`.
* Network state history: Saved by `analyze()` in `run_experiment.py` in `[base_dir]/results/[experiment_name]/[filler_type]/analysis/`
* Plots: Saved by files in `analysis/` in specified directory.
* Stories: Should be in `[home_dir]/narrative/story/`.

Note: `home_dir` and `base_dir` defined in `directories.py`