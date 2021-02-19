Welcome to the generalized_schema_learning wiki! This wiki contains details for the experiments described in our paper.

# Generating Data
* Data generation scripts are in `experiment_creators/`.

# Running Experiments
* Experiments can be run using the `run_on_cluster.py` script.
## Training and Testing
* Fixed Fillers Experiment: `python run_on_cluster.py --experiment-name fixedfiller_AllQs --filler-type fixed_filler --model-names-and-num-epochs RNN-LN_5000 DNC_50 RNN-LN-FW_1000 LSTM-LN_1000 --trial-nums 1 2 3 --test-filenames test.p`
* Variable Fillers Experiment: `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler --model-names-and-num-epochs DNC_30000  LSTM-LN_30000  RNN-LN-FW_30000  RNN-LN_30000  LSTM-LN-five-layer_30000 --trial-nums 1 2 3 --test-filenames test.p`
* Correlation Violation Experiment: `python run_on_cluster.py --experiment-name generate_train3roles_testnewrole_withunseentestfillers_1000personspercategory_24000train_120test --filler-type fixed_filler --model-names-and-num-epochs LSTM-LN_1000 DNC_100 RNN-LN_1000 RNN-LN-FW_1000 --trial-nums 1 2 3 --test-filenames test.p`
* Correlation Violation Experiment, Shuffled Schema: `python run_on_cluster.py --experiment-name generate_train3roles_testnewrole_withunseentestfillers_1000personspercategory_24000train_120test_shuffled --filler-type fixed_filler --model-names-and-num-epochs LSTM-LN_1000 DNC_100 RNN-LN_1000 RNN-LN-FW_1000 --trial-nums 1 2 3 --test-filenames test.p`
* Correlation Retention Experiment: `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions --model-names-and-num-epochs RNN-LN-FW_30000 DNC_30000 --test-filenames test.p test_unseen.p --trial-nums 1 2 3 4 5`
## Analysis of Model Weights and Outputs
* Predictions from Variable Fillers Experiment: `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler --model-names DNC LSTM-LN RNN-LN-FW RNN-LN --trial-nums 1 2 3 --function analyze --checkpoint-filler-type variable_filler`
* Read/Write Weights for DNC from Variable Fillers Experiment: `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler --model-names DNC --trial-nums 1 2 3 --function weights --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --checkpoint-filler-type variable_filler`
* Performance on various distributions for Correlation Retention Experiment:
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_A --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function test --checkpoint-filler-type variable_filler_distributions`
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_B --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function test --checkpoint-filler-type variable_filler_distributions`
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_all_randn_distribution --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function test --checkpoint-filler-type variable_filler_distributions`
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_5050_AB --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function test --checkpoint-filler-type variable_filler_distributions`
* Biases on ambiguous and non-ambiguous examples for Correlation Retention Experiment:
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_5050_AB --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function probe_ambiguous --checkpoint-filler-type variable_filler_distributions`
  * `python run_on_cluster.py --experiment-name variablefiller_AllQs --filler-type variable_filler_distributions_all_randn_distribution --model-names DNC RNN-LN-FW --test-filenames test_QDESSERT.p test_QDRINK.p test_QEMCEE.p test_QFRIEND.p test_QPOET.p test_QSUBJECT.p --trial-nums 1 2 3 4 5 --function probe --checkpoint-filler-type variable_filler_distributions`

# Producing Plots
* The figures from the paper can be produced by the scripts in the `paper_plot_scripts` folder.
* Figures 2 and 3 were created using `create_accuracy_plots.py`.
* Figure 4 was created using `decode_history_singleplot.py`.
* Figure 5 was created using `create_readwrite_weights_plots.py`.
* Figures 6-11 were created using `create_correlation_retention_plots.py`.

# Data, Checkpoints, and Results
* The data and trained checkpoints are available [here](https://drive.google.com/drive/folders/1M3ZyjhUTlkhgOy37-y0_Q8HNQR093VGA?usp=sharing).