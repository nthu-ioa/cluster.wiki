See also [[Juptyer Lab Tips]]

## One-time setup

You will need to do the following before you can use jupyter on the cluster for the first time.

1. Install/Active your python environment [(see here)](https://github.com/kuochuanpan/fomalhaut/wiki/Python)

2. Install Jupyterlab: `conda install -c conda-forge jupyterlab`

You can install jupyterlab into the base conda environment, and/or into any other conda environment you prefer.

## Running a Jupyter Lab Server using SLURM

This is the best-practice way to use jupyter lab on the cluster. 

First, on the cluster login node, create a job script by copying the following example. This could be called `jupyter-slurm.sh` and live under `~/jupyter`. Note that (by default) log files will be written to the same place as this job script.

```bash
#!/bin/bash
#SBATCH --partition mem
#SBATCH --nodelist m01
#SBATCH --nodes 1
#SBATCH --ntasks-per-node 2
#SBATCH --mem-per-cpu 32G
#SBATCH --job-name jupyter
#SBATCH --output jupyter-%J.log

module load python
source activate mypy
cd $HOME
jupyter lab --no-browser --port $MY_PORT_NUMBER
```

This example requests 32GB of RAM and 2 cores. If you need more or fewer resources, please adjust this as needed. We prefer interactive jupyter sessions to run on `m01`. 

If you're happy to over-write the log file every time you start a new server, you can remove the `-%J` from the last `#SBATCH` command.


## One-time setup

1. Install/Active your python environment [(see here)](https://github.com/kuochuanpan/fomalhaut/wiki/Python)

2. Install Jupyterlab: `conda install -c conda-forge jupyterlab`

## Minimal quick instructions 

The following instructions start a jupyter server on `fomalhaut` and connect to it using your local machine. Formalhaut should only be used for very lightweight sessions -- for more serious use of memory or cpu, see the next section below.

On the cluster: 
```
module load python
source activate {any environment with jupyter installed}
jupyter lab --no-browser [can specify --port=XXXX if you want; try to stick to the range 8800-8899]
```
(if you follow the conda environment tip on [[Juptyer Lab Tips]], you don't need the `source activate` step).

In a terminal on your local machine:
```
ssh -fN -L localhost:XXXX:localhost:XXXX {your account name}@fomalhaut.astr.nthu.edu.tw
```
where XXXX is the port that your jupyter session is running on.

In a web browser on your local machine, go to `http://localhost:XXXX`

## Best practice (slightly more complicated)

It's better to run `jupyter` on the memory nodes, because resources on `fomalhaut` are limited. 

The basic idea is the same as above, but with an extra `ssh` step (to hop from `fomalhaut` to a memory node) and using `screen` [(see here)](https://github.com/kuochuanpan/fomalhaut/wiki/Useful-Linux-Tools#screen]) to keep your jupyter server alive on the memory node, even if you log out of the session you use to start it.

The example below assumes you're working on node `m01`.

On m01:
```
screen -S jupyter
module load python
source activate {any environment with jupyter installed}
jupyter lab --no-browser --port=XXXX
<CTRL-A><CTRL-D> (to detach the screen session, leaving the jupyter server running)
```
You can close this session on `m01`, `screen` will keep your jupyter server safe. If you want you can get back to it later by logging back in to `m01` and reattaching to the screen session.

Now, in a terminal on your client machine:
```
ssh -L localhost:XXXX:localhost:XXXX {your account name}@fomalhaut.astr.nthu.edu.tw
```
where XXXX is the port that your jupyter session is running on. The difference with the earlier example is that we don't have `-fN` here, so this will open a terminal on `fomalhaut`. 

In that terminal on fomalhaut, do another hop to `m01` in the same way:
```
ssh -L localhost:XXXX:localhost:XXXX m01
```
where XXXX is the port that your jupyter session is running on.

On your client machine, you should now see the jupyter session on `http://localhost:XXXX` as before.

With a little effort, the two hops above can be combined into a single shell script on your client machine, but doing them separately is easiest to explain and understand.

## Example setup for regular use 

*We need to update this for running on the memory nodes.*

### On the cluster login node

1. login to `fomalhaut`

2. Add `alias jlremote='jupyter lab --no-browser --port=8888'` in your `.zshrc` or `.bashrc`.

3. Active python environment by `source /cluster/home/your_account/anaoncda3/bin/activate python3`

4. Launch Jupyter Lab server by `jlremote`

5. Find the PATH or your jupyter lab `which jupyter`

### On your machine

1. Add the below function in your `.zshrc` or `.bashrc`

```
function jllocal {
  cmd="ssh -Y -fN -L localhost:8888:localhost:8888 ACCOUNT_NAME@fomalhaut.astr.nthu.edu.tw"
  running_cmds=$(ps aux | grep -v grep | grep "$cmd")
  if [[ "$1" == 'kill' ]]; then
    if [ ! -z $running_cmds ]; then
      for pid in $(echo $running_cmds | awk '{print $2}'); do
        echo "killing pid $pid"
        kill -9 $pid
      done
    else
      echo "No jllocal commands to kill."
    fi
  else
    if [ ! -z $n_running_cmds ]; then
      echo "jllocal command is still running. Kill with 'jllocal kill' next time."
    else
      echo "Running command '$cmd'"
      eval "$cmd"
    fi
    url=$(ssh ACCOUNT_NAME@fomalhaut.astr.nthu.edu.tw \
            'JUPYTER_PATH/jupyter notebook list' \
            | grep http | awk '{print $1}')
    echo "URL that will open in your browser:"
    echo "$url"
    open "$url"
  fi
}
``` 

replace `ACCOUNT_NAME` and `JUPYTER_PATH` to your account name and path.

You might need to change the port number if different with 8888

2. Lanunch Jupyter Lab by `jllocal` and then enter your password

3. Stop it by `jllocal kill`

REF: https://benjlindsay.com/posts/running-jupyter-lab-remotely

---

> APC note for future: https://the-littlest-jupyterhub.readthedocs.io/en/latest/install/custom-server.html

The following instructions start a jupyter server on `fomalhaut` and connect to it using your local machine. Formalhaut should only be used for very lightweight sessions -- for more serious use of memory or cpu, see the next section below.

On the cluster: 
```
module load python
source activate {any environment with jupyter installed}
jupyter lab --no-browser [can specify --port=XXXX if you want; try to stick to the range 8800-8899]
```
(if you follow the conda environment tip on [[Juptyer Lab Tips]], you don't need the `source activate` step).

In a terminal on your local machine:
```
ssh -fN -L localhost:XXXX:localhost:XXXX {your account name}@fomalhaut.astr.nthu.edu.tw
```
where XXXX is the port that your jupyter session is running on.

In a web browser on your local machine, go to `http://localhost:XXXX`

## Best practice (slightly more complicated)

It's better to run `jupyter` on the memory nodes, because resources on `fomalhaut` are limited. 

The basic idea is the same as above, but with an extra `ssh` step (to hop from `fomalhaut` to a memory node) and using `screen` [(see here)](https://github.com/kuochuanpan/fomalhaut/wiki/Useful-Linux-Tools#screen]) to keep your jupyter server alive on the memory node, even if you log out of the session you use to start it.

The example below assumes you're working on node `m01`.

On m01:
```
screen -S jupyter
module load python
source activate {any environment with jupyter installed}
jupyter lab --no-browser --port=XXXX
<CTRL-A><CTRL-D> (to detach the screen session, leaving the jupyter server running)
```
You can close this session on `m01`, `screen` will keep your jupyter server safe. If you want you can get back to it later by logging back in to `m01` and reattaching to the screen session.

Now, in a terminal on your client machine:
```
ssh -L localhost:XXXX:localhost:XXXX {your account name}@fomalhaut.astr.nthu.edu.tw
```
where XXXX is the port that your jupyter session is running on. The difference with the earlier example is that we don't have `-fN` here, so this will open a terminal on `fomalhaut`. 

In that terminal on fomalhaut, do another hop to `m01` in the same way:
```
ssh -L localhost:XXXX:localhost:XXXX m01
```
where XXXX is the port that your jupyter session is running on.

On your client machine, you should now see the jupyter session on `http://localhost:XXXX` as before.

With a little effort, the two hops above can be combined into a single shell script on your client machine, but doing them separately is easiest to explain and understand.

## Example setup for regular use 

*We need to update this for running on the memory nodes.*

### On the cluster login node

1. login to `fomalhaut`

2. Add `alias jlremote='jupyter lab --no-browser --port=8888'` in your `.zshrc` or `.bashrc`.

3. Active python environment by `source /cluster/home/your_account/anaoncda3/bin/activate python3`

4. Launch Jupyter Lab server by `jlremote`

5. Find the PATH or your jupyter lab `which jupyter`

### On your machine

1. Add the below function in your `.zshrc` or `.bashrc`

```
function jllocal {
  cmd="ssh -Y -fN -L localhost:8888:localhost:8888 ACCOUNT_NAME@fomalhaut.astr.nthu.edu.tw"
  running_cmds=$(ps aux | grep -v grep | grep "$cmd")
  if [[ "$1" == 'kill' ]]; then
    if [ ! -z $running_cmds ]; then
      for pid in $(echo $running_cmds | awk '{print $2}'); do
        echo "killing pid $pid"
        kill -9 $pid
      done
    else
      echo "No jllocal commands to kill."
    fi
  else
    if [ ! -z $n_running_cmds ]; then
      echo "jllocal command is still running. Kill with 'jllocal kill' next time."
    else
      echo "Running command '$cmd'"
      eval "$cmd"
    fi
    url=$(ssh ACCOUNT_NAME@fomalhaut.astr.nthu.edu.tw \
            'JUPYTER_PATH/jupyter notebook list' \
            | grep http | awk '{print $1}')
    echo "URL that will open in your browser:"
    echo "$url"
    open "$url"
  fi
}
``` 

replace `ACCOUNT_NAME` and `JUPYTER_PATH` to your account name and path.

You might need to change the port number if different with 8888

2. Lanunch Jupyter Lab by `jllocal` and then enter your password

3. Stop it by `jllocal kill`

REF: https://benjlindsay.com/posts/running-jupyter-lab-remotely

---

> APC note for future: https://the-littlest-jupyterhub.readthedocs.io/en/latest/install/custom-server.html