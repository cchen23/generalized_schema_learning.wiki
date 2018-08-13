This page describes the steps to create, run, and analyze an experiment. Instructions to re-create specific experiments are in the [experiments](https://github.com/cchen23/generalized_schema_learning/wiki/Experiments) page.

1. Constructing Datasets.
    a. Write a Schema.
        Define a schema for the Coffee Shop World (CSW) [generator](https://github.com/PrincetonCompMemLab/narrative). This schema determines the possible states of the story and transition probabilities between them.
    b. Generate Stories.
        Generate the desired number of stories using CSW. This repo works with output files using a slightly modified [version](https://github.com/cchen23/narrative) of the CSW generator. This will save three text files containing information about the generated stories.
    c. Convert Stories to Datasets.
        Use `experiment_creators/experiment_writer.py` to generate datasets based on the text files generated in Part (b). For sample usage, see `slurms/write_experiments.sh`.
2. Training and Testing Accuracy.
    a. Run Training/Testing.
    b. Generate Accuracy Plots.
3. Performing Decoding Analysis.    
    a. Run State Analysis for Decoding.
    b. Perform Decoding Analysis.