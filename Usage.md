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

**e.** Use `experiment_creators/get_hardcoded_indices.py` to determine the indices that need to be hard-coded in `data_util.py`. One of the arguments is the wordlist used in the experiment, which is in the `Xy_english.txt` in the experiment's data folder. See `slurms/get_hardcoded_indices.sh` for sample use.

**f.** Update the padding_index and, if needed, FILLER_INDICES (only applicable to variable_filler experiments) for this experiment in `data_util.py`.

## Training and Testing.
### 1. Run Training/Testing.
The `train` function in `run_experiment.py` trains a network and saves accuracies and losses in the experiment's results folder. See the argument descriptions for more details. The `write_run_training()` module in `slurms/run_tests_writer.py` generates bash scripts to train and test networks. 
### 2. Generate Accuracy Plots.
To generate accuracy plots over training epochs, use `analysis/generate_accuracy_plots.py`. To generate accuracy plots over training epochs with error bars to denote maximum and minimum accuracies over multiple trials, use `analysis/generate_accuracy_plots_multitrials.py`. To generate bar charts of accuracy at a specific epoch, use `analysis/generate_accuracy_bargraphs_multitrials.py`.

## Performing Decoding Analysis.  
### 1. Generate Analysis Data.
To obtain network states used in decoding analysis, we run a trained network on a dataset containing 100 samples containing the same input sequence. To generate this dataset, use `experiment_creators/create_analysis_data.py`. See `slurms/create_analysis_data.sh` for sample use.
### 2. Run State Analysis for Decoding.
The `analyze()` function in `run_experiment.py` runs a trained network (whose previously trained state is saved in the experiment's checkpoints directory) on a specified dataset and saves the networks' state histories. The `write_run_analysis()` module in `slurms/run_tests_writer.py` generates bash scripts to run this analysis.
### 3. Fill In Hard-Coded Sections.
The decoding script requires two pieces of hard-coded information: (1) the sequence of words used when running the `analyze()` function in `run_experiment.py` and (2) the indices in the input sequence at which we can find each filler word. These pieces of information are hard-coded in `decode_history.py` in the `filler_indices` and `input_sequences` dictionary, respectively.
To determine this information, use `experiment_creators/get_filler_inputindices.py` to print the input sequence used for analysis. See `slurms/get_filler_inputindices.sh` for sample use.
### 4. Perform Decoding Analysis.
To train and test the decoding map, use `analysis/decode_history.py`. See `slurms/decode_history.sh` for sample use.
### 5. Plot Decoding Analysis Results.
To plot decoding scores over the course of an input sequence, use `analysis/decode_history_singleplot.py`. Note that input sequence is hard-coded.