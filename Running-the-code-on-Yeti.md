All the models with different regularization can be trained in parallel on clusters.

### Prerequisites
* YETI account (user must be part of the **dsi** group)
* Data in the `cp/columbia_data` folder

### First time setup
1. Login to YETI and go to the dsi folder
`ssh YOUR_UNI@yetisubmit.cc.columbia.edu`
`cd /vega/dsi/users`

2. Create your user folder
`mkdir YOUR_UNI`

3. Copy the whole fwMatch repository to your folder. Use scp:
`scp fwMatch yetisubmit.cc.columbia.edu:/vega/dsi/users/YOUR_UNI/`

### Running Model Learning
1. MISSING STEP: RUN DATA PREPARATION SCRIPT. For now, assume you have the data ready in the `cp/columbia_data` folder, but there is one script in the folder `src/DataParsing/runDataParsing.m` that generates these files, but we don't have instructions to run it (talk to Liang)

2. Go to the experiment folder `expt/loopy_model_collection_columbia_data`

3. Start and interactive YETI job (necessary so you can run matlab in YETI)
`qsub -q interactive -I -W group_list=yetidsi`
After you run this line it may take a while (30s), because you actually have to wait in the queue for a job.
Every time you need to run this line again you can use Ctrl+R and start typing qsub.

4. Edit **write_configs_for_loopy.m**. This file is where you are going to put all the configurations for the experiment. Based on the splits you use for each hyper-parameter this script will generate multiple job configurations so the grid search can be run in parallel. Once you are done modifying this file, run `matlab` and then run `write_config_for_loopy.m` inside matlab. This will generate multiple config*.m files, which are the config files for each job to be run in parallel. Actually, the **write_configs_for_loopy.m** script does 2 things:
  * Generates the **config*.m** files for each job that will run in parallel. Each job will try training the model with different parameter settings. 
  * Generates a configuration script for the YETI cluster called **yeti_config.sh**

Other observations:
  * I do not recommend you put your email in the configuration. You will receive way to many emails. Just leave it like it is
  * There is also a **write_configs_for_tree.m** script which will generate configurations for you to learn a tree instead of a loopy model.

5. Exit the interactive job typing `exit`. It turns out you need the interactive job to run matlab, but you have to exit it to submit jobs to the cluster.

6. Run `./start_jobs.sh`. This will submit the jobs to YETI. You can periodically check the status of the job by running `qstat | grep YOUR_UNI`

7. Wait for ~30m and the job should be over. However, sometimes things fail, and here are the things you need to know to do debugging:
  * If there is an error in the matlab scripts the job will not finish. It will appear to be running while it is actually stopped in a debugger because of an error. You can check that by opening the logs in the job_logs folder: `cat job_logs/matoutfile.1`.
  * If you saw there is an error and your job is stopped in a debugger, you need to stop the jobs, you do that first by checking the status of the jobs with `qstat | grep YOUR_UNI` and copying the job identification number on the left (includes the brackets). Then use `qdel 123456[]` (using the true job id) to stop the job.
  * Once the job is stopped you will have more detailed logs in the folder yeti_logs. There are both informational logs and error logs there for all jobs.

8. Once the job is finished, the results will be in the `results` folder (inside the experiment). You will have one file per job, and now you need to merge them. There is a matlab script to do that, so you have to start an interactive job again `qsub -q interactive -I -W group_list=yetidsi`, open matlab, and run `merge_all_models`. This will create a `results/model_collection.mat` file.

9. What I usually do at this point is to download the `model_collection.mat` file to my computer so I can do the plots I want locally. You can use scp again:
`scp yetisubmit.cc.columbia.edu:/vega/dsi/users/YOUR_UNI/expt/loopy_model_collection_columbia_data/results/model_collection.mat ./`

10. To see what you can do with this model_collection check out the experiments that start with "comparing...". But also check the short list below:
  * GetOptimalTheta(): will return the optimal model. From all different configurations tried this method will return the one with best test log-likelihood.

### Tips and Tricks
* If you want to copy something to YETI you can use: `scp dir_you_want_to_move_there yetisubmit.cc.columbia.edu:/vega/dsi/users/darpa/`
* If you want to copy something from YETI you can use: `scp yetisubmit.cc.columbia.edu:/vega/dsi/users/darpa/dir_you_want_to_pull ./`