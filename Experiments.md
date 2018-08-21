This page contains instructions for re-creating specific experiments. These instructions assume that the [modified CSW code](https://github.com/cchen23/narrative) is in `home_dir` and the code in this repo is in `base_dir`, where `home_dir` and `base_dir` are defined in `directories.py`. (In the following commands, `[base_dir]` should be replaced with the directory that `base_dir` is set to in `directories.py`.)

In this repo we include pre-generated data and checkpoints of trained networks in `data.zip` and `checkpoints.zip`, respectively.

# Experiment 1: Fixed, Previously Seen Fillers.
1. Generate Stories.
* `python [base_dir]/narrative/src/run_engine.py fixedfiller_train 80000 1`
* `python [base_dir]/narrative/src/run_engine.py fixedfiller_test 20000 1`  
* `python [base_dir]/narrative/combine_storyfolders.py fixedfiller_train_gensymbolicstates_80000_1 fixedfiller_test_gensymbolicstates_20000_1 fixedfiller_gensymbolicstates_100000_1`
2. Generate Inputs and Outputs.
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=fixedfiller_gensymbolicstates_100000_1 --gen_type=NONE`
3. Generate Word Vectors.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py fixedfiller_gensymbolicstates_100000_1_AllQs`
4. Generate Split Datasets.
* `python [base_dir]/generalized_schema_learning/experiment_creators/split_data.py fixedfiller_gensymbolicstates_100000_1_AllQs "['QDessert_bought','QDrink_bought','QEmcee','QFriend','QPoet','QSubject']" "['Sarah','tea','sorbet','coffee','mousse','juice','QDrink_bought','pastry','Jane','John','milk','Order_dessert','BEGIN','espresso','Subject_performs','Olivia','Anna','Say_goodbye','Emcee_intro','Sit_down','?','Order_drink','Pradeep','QSubject','END','zzz','Poet_performs','cheesecake','QFriend','Bill','QDessert_bought','chocolate','water','cookie','QEmcee','cupcake','latte','QPoet','Will','Julian','candy','cake','Mariko','Subject_declines']"`
5. Train and Test.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=fixedfiller_gensymbolicstates_100000_1_AllQs --filler_type=fixed_filler--model_name=[model] --num_epochs=2000 --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
6. Generate Accuracy Plots.
* `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Seen Fillers" --trial_num=0`

# Experiment 2: Fixed, Previously Unseen Fillers.
1. The same as Step 1 in Experiment 1.
2. Generate Inputs and Outputs.
* `python [base_dir]/generalized_schema_learning/experiment_creators/experiment_writer.py --exp_name=fixedfiller_gensymbolicstates_100000_1 --gen_type=TESTUNSEEN`
3. Generate Word Vectors.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_embedding.py fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs`
4. Generate Split Datasets.
* `python [base_dir]/generalized_schema_learning/experiment_creators/split_data.py fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs "['QDessert_bought','QDrink_bought','QEmcee','QFriend','QPoet','QSubject']" "['Sarah','tea','sorbet','coffee','mousse','juice','QDrink_bought','pastry','Jane','John','milk','Order_dessert','BEGIN','espresso','Subject_performs','Olivia','Anna','Say_goodbye','Emcee_intro','Sit_down','?','Order_drink','Pradeep','QSubject','END','zzz','Poet_performs','cheesecake','QFriend','Bill','QDessert_bought','chocolate','water','cookie','QEmcee','cupcake','latte','QPoet','Will','Julian','candy','cake','Mariko','Subject_declines']"`
5. Train and Test.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=fixed_filler--model_name=[model] --num_epochs=6000 --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
6. Generate Accuracy Plots.
* `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=fixedfiller_gensymbolicstates_100000_1_testunseen_AllQs/fixed_filler/ --exp_title="Fixed Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --trial_num=0`

# Experiment 3: Variable, Previously Unseen Fillers.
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
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=variable_filler --model_name=[model] --num_epochs=30000 --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=train --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject --filler_type=variable_filler --model_name=[model] --num_epochs=3000 --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
6. Generate Accuracy Plots.
* `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="AllQs, Previously Unseen Fillers" --trial_num=0`
* `python [base_dir]/generalized_schema_learning/analysis/generate_accuracy_plots.py --exp_folder=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject/variable_filler/ --exp_title="Variable Random Representation" --exp_title2="QSubject, Previously Unseen Fillers" --trial_num=0`
# Experiment 4: Decoding.
1. Generate Analysis Data.
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_analysis_data.py variablefiller_gensymbolicstates_100000_1_testunseen_AllQs`
* `python [base_dir]/generalized_schema_learning/experiment_creators/create_analysis_data.py variablefiller_gensymbolicstates_100000_1_testunseen_QSubject`
2. Save Network States.
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=analyze --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_AllQs --filler_type=variable_filler --model_name=[model] --test_filename=test_analyze.p --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
* `python [base_dir]/generalized_schema_learning/run_experiment.py --function=analyze --exp_name=variablefiller_gensymbolicstates_100000_1_testunseen_QSubject --filler_type=variable_filler --model_name=[model] --test_filename=test_analyze.p --trial_num=0` (Replace `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)
3. Train and Test Decoding.
* `python [base_dir]/generalized_schema_learning/analysis/decode_history.py AllQs 30000 [filler] [model]` (replace `[filler]` with each role (Dessert, Drink, Emcee, Friend, Poet, Subject) and `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`).
* `python [base_dir]/generalized_schema_learning/analysis/decode_history.py QSubject 3000 [filler] [model]` (Replace `[filler]` with each role (Dessert, Drink, Emcee, Friend, Poet, Subject) and `[model]` with each model (`RNN-LN`, `LSTM-LN`, `RNN-LN-FW`, `NTM2`.)