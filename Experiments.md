This page contains instructions for re-creating specific experiments. These instructions assume that the [modified CSW code](https://github.com/cchen23/narrative) is in `home_dir` and the code in this repo is in `base_dir`, where `home_dir` and `base_dir` are defined in `directories.py`. (In the following commands, `[base_dir]` should be replaced with the directory that `base_dir` is set to in `directories.py`.)

In this repo we include pre-generated data and checkpoints of trained networks in `data.zip` and `checkpoints.zip`, respectively.

# Experiment 1: Fixed, Previously Seen Fillers.
Note: The code for step 1 is in `[narrative](https://github.com/cchen23/narrative)/slurms/experiment1and2.sh`. The code for the remaining steps is in `generalized_schema_learning/slurms/experiment1.sh`.
1. Generate Stories.
* `python [base_dir]/narrative/src/run_engine.py fixedfiller_train 80000 1`
* `python [base_dir]/narrative/src/run_engine.py fixedfiller_test 20000 1`  
* `python [base_dir]/narrative/combine_storyfolders.py fixedfiller_train_gensymbolicstates_80000_1 fixedfiller_test_gensymbolicstates_20000_1 fixedfiller_gensymbolicstates_100000_1`
2. Generate Inputs and Outputs.
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=fixedfiller_gensymbolicstates_100000_1 --gen_type=NONE`
3. Generate Word Vectors.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py fixedfiller_gensymbolicstates_100000_1_AllQs`
4. Generate Split Datasets.
* `python [base_dir]/generalized_schema_learning/experiment_creators/split_data.py fixedfiller_gensymbolicstates_100000_1_AllQs "['QDessert_bought','QDrink_bought','QEmcee','QFriend','QPoet','QSubject']" "['Sarah', 'tea', 'sorbet', 'coffee', 'mousse', 'juice', 'QDrink_bought', 'pastry', 'latte', 'Jane', 'John', 'milk', 'Order_dessert', 'BEGIN', 'Too_expensive', 'espresso', 'Subject_performs', 'Olivia', 'Anna', 'Say_goodbye', 'Emcee_intro', 'Sit_down', '?', 'Order_drink', 'Pradeep', 'QSubject', 'END', 'zzz', 'Poet_performs', 'cheesecake', 'QFriend', 'Bill', 'QDessert_bought', 'chocolate', 'water', 'cookie', 'QEmcee', 'cupcake', 'QPoet', 'Will', 'Julian', 'candy', 'cake', 'Mariko', 'Subject_declines']"`
5. Train and Test.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=fixedfiller_gensymbolicstates_100000_1_AllQs --filler_type=fixed_filler--model_name=[model] --num_epochs=2000 --trial_num=[trial_num]` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`) and `[trial_num]` with the identifier number of a trial.)
6. Generate Accuracy Plots.
* For learning curves: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Seen Fillers" --num_smooth=10 --trial_num=[trial_num] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.023`
* For learning curves denoting average performance over multiple trials, with error bars for maximum and minimum accuracies: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots_multitrials.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_AllQs/fixed_filler/ --xlim=1000 --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Seen Fillers" --num_smooth=10 --trial_nums=[0,1,2] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.023`
* For bar plots: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_bargraphs_multitrials.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Seen Fillers" --save="False" --chance_rate=0.023 --epochs_dict='{"RNN-LN":1000, "LSTM-LN":1000, "RNN-LN-FW":50, "NTM2":50}' --trial_nums="[0,1,2]"`

# Experiment 2: Fixed, Previously Unseen Fillers.
Note: The code for step 1 is in `[narrative](https://github.com/cchen23/narrative)/slurms/experiment1and2.sh`. The code for the remaining steps is in `generalized_schema_learning/slurms/experiment2.sh`.
1. The same as Step 1 in Experiment 1.
2. Generate Inputs and Outputs.
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=fixedfiller_gensymbolicstates_100000_1 --gen_type=TESTUNSEEN`
3. Generate Word Vectors.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs`
4. Generate Split Datasets.
* `python [base_dir]/generalized_schema_learning/experiment_creators/split_data.py fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs "['QDessert_bought','QDrink_bought','QEmcee','QFriend','QPoet','QSubject']" "['Sarah', 'tea', 'sorbet', 'coffee', 'mousse', 'juice', 'QDrink_bought', 'pastry', 'latte', 'Jane', 'John', 'milk', 'Order_dessert', 'BEGIN', 'Too_expensive', 'espresso', 'Subject_performs', 'Olivia', 'Anna', 'Say_goodbye', 'Emcee_intro', 'Sit_down', '?', 'Order_drink', 'Pradeep', 'QSubject', 'END', 'zzz', 'Poet_performs', 'cheesecake', 'QFriend', 'Bill', 'QDessert_bought', 'chocolate', 'water', 'cookie', 'QEmcee', 'cupcake', 'QPoet', 'Will', 'Julian', 'candy', 'cake', 'Mariko', 'Subject_declines']"`
5. Train and Test.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=fixed_filler--model_name=[model] --num_epochs=6000 --trial_num=[trial_num]` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`) and `[trial_num]` with the identifier number of a trial.)
6. Generate Accuracy Plots.
* For learning curves: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --num_smooth=10 --trial_num=[trial_num] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.023`
* For learning curves denoting average performance over multiple trials, with error bars for maximum and minimum accuracies: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots_multitrials.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs/fixed_filler/ --xlim=1000 --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --num_smooth=10 --trial_nums=[0,1,2] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.023`
* For bar plots: `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_bargraphs_multitrials.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --save="False" --chance_rate=0.023 --epochs_dict='{"RNN-LN":3000, "LSTM-LN":200, "RNN-LN-FW":50, "NTM2":50}' --trial_nums="[0,1,2]"`

# Experiment 3: Variable, Previously Unseen Fillers.
Note: The code for step 1 is in `[narrative](https://github.com/cchen23/narrative)/slurms/experiment3.sh`. The code for the remaining steps is in `generalized_schema_learning/slurms/experiment3.sh`.
1. Generate Stories.
* `python [base_dir]/narrative/src/run_engine.py variablefiller_train 80000 1`
* `python [base_dir]/narrative/src/run_engine.py variablefiller_test 20000 1`  
* `python [base_dir]/narrative/combine_storyfolders.py variablefiller_train_gensymbolicstates_80000_1 variablefiller_test_gensymbolicstates_20000_1 variablefiller_gensymbolicstates_100000_1`
2. Generate Inputs and Outputs.
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=variablefiller_gensymbolicstates_100000_1 --gen_type=TESTUNSEEN`
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=variablefiller_gensymbolicstates_100000_1 --gen_type=TESTUNSEEN --poss_qs=Subject`
3. Generate Word Vectors.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py variablefiller_gensymbolicstates_100000_1_testunseen_AllQs`
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py variablefiller_gensymbolicstates_100000_1_testunseen_QSubject`
4. Generate Split Datasets.
* `python [base_dir]/generalized_schema_learning/experiment_creators/split_data.py variablefiller_gensymbolicstates_100000_1_testunseen_AllQs "['QDessert_bought','QDrink_bought','QEmcee','QFriend','QPoet','QSubject']" "['EmceeFillerTest','QSubject','QDrink_bought','Order_dessert','BEGIN','Too_expensive','FriendFillerTrain','PersonFillerTest','Subject_performs','Say_goodbye','Emcee_intro','Sit_down','?','Order_drink','PoetFillerTrain','END','zzz','Poet_performs','QFriend','DrinkFillerTest','PoetFillerTest','QDessert_bought','QPoet','QEmcee','FriendFillerTest','EmceeFillerTrain','DessertFillerTrain','DrinkFillerTrain','PersonFillerTrain','DessertFillerTest','Subject_declines']"`
5. Train and Test.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=variable_filler --model_name=[model] --num_epochs=30000 --trial_num=[trial_num]` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`) and `[trial_num]` with the identifier number of a trial.)
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject --filler_type=variable_filler --model_name=[model] --num_epochs=3000 --trial_num=[trial_num]`
6. Generate Accuracy Plots.
* For learning curves:
  * `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --trial_num=[trial_num] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.013`
  * `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="QSubject, Previously Unseen Fillers" --trial_num=[trial_num] --chance_rate=0.013`
* For learning curves denoting average performance over multiple trials, with error bars for maximum and minimum accuracies:
  * `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots_multitrials.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs/variable_filler/ --xlim=30000 --exp_title="Variable Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --trial_nums=[0,1,2] --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.013`
    * `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots_multitrials.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject/variable_filler/ --xlim=3000 --exp_title="Variable Random Representation" --exp_title2="QSubject, Previously Unseen Fillers" --trial_nums=[0,1,2] --chance_rate=0.013`
* For bar plots:
  * `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_bargraphs_multitrials.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --save="True" --split_queries="QDessert,QDrink,QEmcee,QFriend,QPoet,QSubject" --chance_rate=0.023 --epochs_dict='{"RNN-LN":30000, "LSTM-LN":30000, "RNN-LN-FW":30000, "NTM2":30000}' --trial_nums="[0,1,2]"`
  *`python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_bargraphs_multitrials.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="QSubject, Previously Unseen Fillers" --save="True" --chance_rate=0.023 --epochs_dict='{"RNN-LN":3000, "LSTM-LN":3000, "RNN-LN-FW":3000, "NTM2":3000}' --trial_nums="[0,1,2]"`

# Experiment 4: Decoding.
Note: The code for these steps is in `generalized_schema_learning/slurms/experiment4.sh`.
1. Generate Analysis Data.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_analysis_data.py variablefiller_gensymbolicstates_100000_1_testunseen_AllQs`
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_analysis_data.py variablefiller_gensymbolicstates_100000_1_testunseen_QSubject`
2. Save Network States.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=analyze --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=variable_filler --model_name=[model] --test_filename=test_analyze.p --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=analyze --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject --filler_type=variable_filler --model_name=[model] --test_filename=test_analyze.p --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
3. Train and Test Decoding.
* `python [base_dir]/generalized_schema_learning/analysis/decode_history.py AllQs 30000 [filler] [model]` (replace `[filler]` with each role (Dessert, Drink, Emcee, Friend, Poet, Subject) and `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`).
* `python [base_dir]/generalized_schema_learning/analysis/decode_history.py QSubject 3000 [filler] [model]` (Replace `[filler]` with each role (Dessert, Drink, Emcee, Friend, Poet, Subject) and `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
4. Generate plots.
* `python [base_dir]/generalized_schema_learning/analysis/decode_history_singleplot.py AllQs 30000 [model]`
* `python /home/cc27/Thesis/generalized_schema_learning/analysis/decode_history_singleplot.py QSubject 3000 [model]`
