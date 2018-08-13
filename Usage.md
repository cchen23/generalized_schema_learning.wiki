This page describes the steps to create, run, and analyze an experiment. Instructions to re-create specific experiments are in the [experiments](https://github.com/cchen23/generalized_schema_learning/wiki/Experiments) page.

## Constructing Datasets.
### 1. Write a Schema.
Define a schema for the Coffee Shop World (CSW) [generator](https://github.com/PrincetonCompMemLab/narrative). This schema determines the possible states of the story and transition probabilities between them.

### 2. Generate Stories.
Generate the desired number of stories using CSW. This repo works with output files using a slightly modified [version](https://github.com/cchen23/narrative) of the CSW generator. This will save three text files containing information about the generated stories.

### 3. Convert Stories to Datasets.
**a.** Use `experiment_creators/experiment_writer.py` to generate inputs and outputs based on the text files generated in Part (2). For sample usage, see `slurms/write_experiments.sh`.

**b.** Use `experiment_creators/create_embedding.py` to randomly generate word vectors.

**c.** For experiments in which you would like to test split accuracy (the accuracy on each type of query), run `experiment_creators/split_data.py`. See `slurms/split_data.sh` for sample use.

**d.**  If needed, update `train()` in `run_experiment.py` to compute and save split test accuracies.

**e.** Use `experiment_creators/get_hardcoded_indices.py` to determine the indices that need to be hard-coded in `data_util.py` and `analysis/decode_history.py`. One of the arguments is the wordlist used in the experiment, which is in the `Xy_english.txt` in the experiment's data folder. See `slurms/get_hardcoded_indices.sh` for sample use.

**f.** Update the padding_index and, if needed, FILLER_INDICES (only applicable to variable_filler experiments) for this experiment in `data_util.py`.

## Training and Testing.
### 1. Run Training/Testing.
The `train` function in `run_experiment.py` trains a network and saves accuracies and losses in the experiment's results folder. See the argument descriptions for more details. `slurms/run_tests_writer.py` contains a module to generate bash scripts to train and test networks. 
### 2. Generate Accuracy Plots.
To generate accuracy plots, use `analysis/generate_accuracy_plots.py`.

##. Performing Decoding Analysis.    
###. Run State Analysis for Decoding.
    b. Perform Decoding Analysis.