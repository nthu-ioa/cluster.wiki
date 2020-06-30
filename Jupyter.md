See also [[Juptyer Lab Tips|Jupyter-Lab-Tips]] and [[instructions for setting up SSH keys |https://github.com/nthu-ioa/cluster/wiki/SSH-Keys]].

Jupyter is a good way to work interactively with python on remote machines. 

After some initial setup (see one-time setup below), the basic idea is to:

1. Start a jupyter lab server on the `m01` node using Slurm.
2. Connect to that server from your personal machine using an ssh tunnel.

## One-time setup

You will need to do the following before you can use jupyter on the cluster for the first time.

1. Install and activate your python conda environment: see [[Python]].

2. Install Jupyterlab: `conda install -c conda-forge jupyterlab`

You can install jupyterlab into any of your conda environments.

3. If you have never logged on to the `m01` node before: from fomalhaut, `ssh m01` and answer 'yes' to the question about trusting the host. 

Do all the above before starting to follow the instructions below.

4. A recent change to jupyterlab has introduced an extra "one-off" step. This comes *after* you have followed the steps below. The first time you successfully connect your browser to a jupyterlab session, you will be asked to enter your **token** and set a password. The token can be found in the log file of your jupyter job (look for `token=` followed by a long number). Copy and paste that number into the box that jupyter provides, then choose a password. You will be asked for this password whenever you connect in future. The point of this password is to stop other clusters users connecting to your jupyter sessions! 

## Running a Jupyter Lab Server using SLURM

This is the best-practice way to use jupyter lab on the cluster. 

First, on the cluster login node, create a job script by copying the following example. This could be called `jupyter-slurm.sh` and live under `~/jupyter`. Note that (by default) log files will be written to the same place as this job script.

* You need to replace `MY_PORT_NUMBER` with a valid port number (the default is 8888, but you should choose a favorite number between 8888 and 9999). Your session might end up on a different port if the number you ask for is taken, so you will need to check the log.
* The line `source activate NAME_OF_YOUR_CONDA_ENVIRONMENT` only applies if you want to start jupyter in a specific conda environment. Note that, if you follow the environment kernel tip on [[Jupyter Lab Tips]], you can switch environments within the jupyter session: you certainly don't need this line in that case.

```bash
#!/bin/bash
#SBATCH --partition mem
#SBATCH --nodelist m01
#SBATCH --nodes 1
#SBATCH --ntasks-per-node 1
#SBATCH --cpus-per-task 1
#SBATCH --mem 32G
#SBATCH --job-name jupyter
#SBATCH --output /data/YOUR_USERNAME/jupyter-%J.log
#SBATCH --time 3-0

module load python
source activate NAME_OF_YOUR_CONDA_ENVIRONMENT
cd /
srun jupyter lab --no-browser --port MY_PORT_NUMBER
```

This example requests 32GB of RAM and 1 core for 3 days. If you need more or fewer resources, please adjust this as needed. 

We prefer jupyter sessions to run on `m01`. The `cd /` line is just to set the root of the file tree in jupyterlab to something more useful than the directory where your job script lives. In this case it sets the root of the jupyter file tree to be the root of our file system, from which you can access `/cluster/home/yourusername` and `/data/yourusername`. See our page on [[Slurm]] for the meaning of `srun`.

If you're happy to over-write the log file every time you start a new server, you can remove the `-%J` from the last `#SBATCH` command. You can change the path if you don't want the log file(s) in the root of your data space (for example, you could create `/data/your_username/jupyter` and send the logs there instead).

Submit this job script, verify that the job is running on the cluster and check its Slurm JOB_ID. For example:
```bash
sbatch jupyter-slurm.sh
squeue
```
Your job will now stay running until you kill it with `scancel {JOB ID}`. 

## Connecting to your jupyter session with an SSH tunnel

First, follow the instructions for [setting up an internal ssh key on the cluster](https://github.com/nthu-ioa/cluster/wiki/SSH-Keys#internal-ssh-keys-on-cluster).

Now, on your local machine, you should be able to connect to the jupyter server with an SSH tunnel as follows
```
ssh {your account name}@fomalhaut.astr.nthu.edu.tw -L PORT:localhost:PORT ssh m01 -L PORT:localhost:PORT
```
where PORT is MY_PORT_NUMBER from the previous step. To save typing, you could make this into a shell script (which you could call e.g. `clusterjpt`):

```bash
#!/bin/sh
ssh {your account name}@fomalhaut.astr.nthu.edu.tw -L $1:localhost:$1 ssh m01 -L $1:localhost:$1
```

Then `./clusterjpt 8888` would connect you to your `m01` jupyter session on port 8888.

If you have an entry for fomalhaut in your local `.ssh/config` ([instructions here](https://github.com/nthu-ioa/cluster/wiki/Cluster-Login#ssh-configuration)) you would only need `ssh fomalhaut -L ...` in the lines above.

⚠️ **The first time you connect, you will need to follow point 4 under the "one-time setup" heading at the top of this page to set a jupyter lab password.** ⚠️ 

## Jupyter kernels for your conda environments

At the top right of a jupyter notebook there is a drop-down menu that lets you choose different *kernels*. You can think of a kernel as being the same thing as a conda environment.

Jupyter doesn't automatically know about your conda environments, so you have to tell it about them if you want them to show up in this menu. If you have a conda environment called 'myenv' you can make it appear in the menu with the following two steps (in a terminal):

1. `source activate myenv`
2. `python -m ipykernel install --user --name myenv --display-name "Python (myenv)"`

You only need to do this once. When you select "Python (myenv)" from the kernels menu in your notebook, the code in the notebook will execute in that conda environment (i.e. using the interpreter associated with that environment, and when you import a package, you will get the package from that environment).