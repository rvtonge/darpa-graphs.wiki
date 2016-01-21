All the models with different regularization can be trained in parallel on clusters. Sample experimental framework is in `expt/sample_experiment` folder. You can use copy of this folder to run your experiments on cluster. 

### First time setup
1. In `get_real_data.m` change the path to the folder where your data is stored. 

2. Change and run `write_configs_for_loopy.m` (or `write_configs_for_tree.m` or `write_configs_for_naive.m`) to generate config files. All the configurations can be run parallelly on the cluster. You can submit the jobs using these config files by running `run.sh` in the home folder. 

3. Results are stored as separate `.mat` files in the `expt/[your_experiment_folder]/Results/`. You can finally run the `merge_all_models.m` to merge all the models and store is in the `expt/[your_experiment_folder]/Results/` folder as `model_collection.mat`.  