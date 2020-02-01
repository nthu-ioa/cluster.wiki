The batch queue system on our cluster is called SLURM. This manages the resources allocated to jobs running on the compute nodes.

### Other examples / tutorials

* https://helpdesk.strw.leidenuniv.nl/wiki/doku.php?id=slurm_tutorial

### Basic commands

Inspect the state of the queues: `squeue`

Submit a job script: `sbatch my_job.sh`

See `sbatch --help` or `srun --help` for the options to request different resources.

Kill a job using its job ID: `scancel 12345`

### Interactive jobs

The important things are: single node, get a terminal with `--pty`, start a shell (zsh in these examples).

Single node, 8 logical cores for 1 hour:

`srun --nodes=1 --ntasks-per-node=8 --time=1:00:00 --pty zsh`

Some options can be shortened, e.g. `-N1` instead of `--nodes=1` (see `srun --help`).

Specify a partition and request a specific amount of RAM:

`srun -N1 --ntasks-per-node=1 --time=1:00:00 --mem=32GB -p mem --pty zsh`

### Environment variables

### Example job scripts

```zsh
#!/bin/zsh
#SBATCH --ntasks=8 
#SBATCH --time=01:00:00

module purge
module load python
source activate mycondaenvironment

python do_something.py
```

### Information about jobs

While the job is running, use squeue.

After the job has run, use `sacct`. This will only be available for ~5 minutes after the job has completed.

If you know the job ID, you can get essential information using:
```
seff JOBID
```
even when the job no longer shows up in `sacct`.


#### Array jobs

```
#SBATCH --array=1-10
#SBATCH -o job.%A.%a.out
#SBATCH -e job.%A.%a.err
```

Each instance of the job will have `$SLURM_ARRAY_TASK_ID` set individually (in this example, from 1 to 10).

### Torque-to-Slurm

* [[Old instructions for Torque|queues-torque]]

https://hpcc.usc.edu/support/documentation/pbs-to-slurm/

#### Important things about Slurm if you're used to Torque

* What Torque calls "queues" (`-q`), Slurm calls "partitions" (`-p`); the option `-q` to `srun` does something else.

* Slurm jobs inherit the environment variables of the shell that they are submitted from (including those added with module commands). If you want a clean environment, use the option `#SBATCH --export=NONE` in your job script. If you just want a clean set of modules, remember to call `module purge` in your script. 

* With Slurm, the working directory when the job starts is the directory of the job script (not the current working directory when you submit, not your home directory).

* With Slurm, the commands to inspect the queues, submit jobs etc. work on the nodes too, so running jobs can call them.

* Slurm can understand torque scripts (with #PBS options). It's probably better not to rely on this, especially if your #PBS options are complicated.