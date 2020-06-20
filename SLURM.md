The batch queue system on our cluster is called Slurm. This manages the resources allocated to jobs running on the compute nodes. Slurm replaces our previous Torque/PBS system.

### Contents 

* [[Basic commands | https://github.com/nthu-ioa/cluster/wiki/SLURM#basic-commands]]
* [[Interactive jobs | https://github.com/nthu-ioa/cluster/wiki/SLURM#interactive-jobs]]
* [[Logs | https://github.com/nthu-ioa/cluster/wiki/SLURM#logs]]
* [[Getting information about jobs | https://github.com/nthu-ioa/cluster/wiki/SLURM#information-about-jobs]]
* [[Environment variables | https://github.com/nthu-ioa/cluster/wiki/SLURM#environment-variables]]

* [[Important notes about using Python, Conda and Jupyter with Slurm | https://github.com/nthu-ioa/cluster/wiki/Slurm:-Conda-and-Jupyter]]
* [[Job arrays | https://github.com/nthu-ioa/cluster/wiki/Slurm:-Job-Arrays]]
* [[Slurm and GPUS | https://github.com/nthu-ioa/cluster/wiki/Slurm:-GPUs]]

### Other examples / tutorials for Slurm

There is lots of useful information about Slurm on the web. If you find helpful information, please add a link here.

* https://helpdesk.strw.leidenuniv.nl/wiki/doku.php?id=slurm_tutorial
* https://arc-ts.umich.edu/beta/slurm-user-guide/
* https://docs.rc.fas.harvard.edu/kb/convenient-slurm-commands/
* https://www.mpcdf.mpg.de/services/computing/software/languages-1/python
* https://rcc.uchicago.edu/docs/tutorials/kicp-tutorials/running-jobs.html

Remember that our system might not be configured in exactly the same way as those referred to in the pages below. Our current slurm version is 19.05.4.

### Basic commands

See also the Slurm manual: https://slurm.schedmd.com/quickstart.html

Inspect the current state of the queues: `squeue`

```bash
fomalhaut> squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
               173       mem      zsh apcooper  R   15:57:57      1 m01
```

Keywords: jobs have a JOBID and NAME. They run on PARTITIONS. Partitions are groups of NODES. Nodes have resources including cpus, memory, and GPUs (for the gpu partition only). 

Users submit requests for these resources to Slurm using the `sbatch` and `srun` commands. 

Submit a job script: `sbatch my_job.sh`

See `sbatch --help` or `srun --help` for the options to request different resources.

Kill a job using its job ID: `scancel 12345`

### Interactive jobs

The important things are: use a single node, get a terminal with `--pty`, start a shell (bash in these examples).

The simplest command to get an interactive shell is:

`srun --pty bash`

With no extra options, you will be allocated 2 threads on the CPU queue with access to 8 GB of RAM. Your session will have a lifetime of 10 days. You can (and ideally should) request a shorter runtime and only the resources you need for your job.

Single node, reserve 8 logical cores for 1 hour, start bash:

`srun --nodes=1 --ntasks-per-node=1 --cpus-per-task=8 --time=1:00:00 --pty bash`

Some options can be shortened, e.g. `-N1` instead of `--nodes=1` (see `srun --help`).

Specify a partition and request a specific amount of RAM:

`srun -N1 --ntasks-per-node=1 --time=1:00:00 --mem=32GB -p mem --pty zsh`

If you are curious about why `srun` is used for interactive jobs and what is the difference between `srun` and `sbatch`, see this [this StackOverflow post](https://stackoverflow.com/questions/43767866/slurm-srun-vs-sbatch-and-their-parameters).

**_We prefer uses only use interactive sessions for *really* interactive work, and we strongly discourage starting long-running jobs in interactive terminals._** 

### Logs

By default, STDOUT and STDERR are combined into one log stream. To specify a file for this log:
```
#SBATCH -o %x.%a.out
```
The `%x` will be replaced with the job name, and the `%a` will be replaced with the job id (see also below). You don't have to use these wildcards (e.g. `-o mylogfile.out` is fine) they can be helpful (for example if you don't want to overwrite old logs with new ones).

To write STDERR to a separate file, add:
```
#SBATCH -e %x.%a.err
```

:warning: 
**IMPORTANT:** Please **write your *logs* into the `/data` filesystem**, not into `/cluster/home`!
:warning: 

### Environment variables

`sbatch` sets lots of useful environment variables that allow your jobs to learn about the Slurm environment they're running in: https://slurm.schedmd.com/sbatch.html#lbAK

### Example job scripts

```bash
#!/bin/bash
#SBATCH --ntasks=8 
#SBATCH --time=01:00:00
#SBATCH --mem=32G

module purge
module load python

srun python do_something.py
```

You are encouraged to write your job scripts in bash if possible (currently you may run into trouble loading modules if you use other shells).

#### Note on conda environments

If you want to use a conda environment, the following will work:

```bash
#!/bin/bash
#SBATCH --ntasks=8 
#SBATCH --time=01:00:00
#SBATCH --mem=32G

module purge
module load python
source activate mycondaenvironment

srun python do_something.py
```

**However**, this will break if it is _submitted_ from a shell in which a conda environment is already activated. The reason for this is complicated (it has to do with how slurm propagates environment variables).

The following version should always work (if you use the bash shell):

```bash
#!/bin/bash
#SBATCH --ntasks=8 
#SBATCH --time=01:00:00
#SBATCH --mem=32G
#SBATCH --export=NONE

source ~/.bash_profile

module purge
module load python
source activate mycondaenvironment

srun python do_something.py
```

The `#SBATCH --export=NONE` line stops slurm propagating _any_ environment variables from the submitting shell. Slurm does not start a login shell, so you have to explicitly source any configuration files that you need to set up your environment. For example, I define custom MODULEPATHs in my `~/.bash_profile`, so I need to `source ~/.bash_profile` in the slurm job script.

You may want to add:

```
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
```

in your batch scripts to prevent python packages like numpy, numexpr and numba from creating many threads. These packages usually think you have access to all the cores on a machine even if you have only reserved a few of them with `--cpus-per-task`. For python multiprocessing jobs, you usually want multiple tasks with only one cpu/thread per task.

See also:
* https://www.mpcdf.mpg.de/services/computing/software/languages-1/python

### Information about jobs

While the job is running, use squeue for an overview.

Use sstat for details on resource usage:
```
sstat -o JobID,MaxRSS,AveRSS,MaxPages,AvePages,AveCPU,MaxDiskRead,MaxDiskWrite 173
```

After the job has run, use `sacct`. This will only be available for ~5 minutes after the job has completed.

If you know the job ID, you can get a nice summary of essential information for completed jobs using:
```
seff JOBID
```
This will work even when the job no longer shows up in `sacct`.


#### Array jobs

Array jobs are useful for running many similar instances of a single program. Each instance has a unique 'index' that it can access through environment variables and wildcards in `sbatch` commands. 

Grouping jobs into arrays is more efficient and easier to control than using your own loop to submit multiple individual instances of a jobscript. For example, you can easily cancel all the jobs at once.

The basic syntax for a 10-element array job is:
 
```
#SBATCH --array=0-9
```
Of course, you could also call `sbatch` as `sbatch --array=0-9`, rather than put this line in the jobscript. The indices can be anything you like, for example:

`sbatch --array=88,99,888,999`

Access the job ID and array index within other `sbatch` commands using wildcards. For example, to write a separate log file for each element of the array, give the logs unique names as follows:
```
#SBATCH -o job.%A.%a.out
#SBATCH -e job.%A.%a.err
```

`%A` is the job array's master job allocation number (same for all elements).
`%a` is the job array ID (index) number (different for each element).

For the definitions of other wildcards, see "filename pattern" on this page: https://slurm.schedmd.com/sbatch.html.

Environment variables (e.g. `SLURM_ARRAY_JOB_ID`, `SLURM_ARRAY_TASK_ID`) provide these numbers outside `sbatch`, so you can pass them, for example, as arguments to your code. See https://slurm.schedmd.com/job_array.html for details, especially the section "Job ID and Environment Variables".

**TIP:** You can limit your array jobs to only run a given number of elements simultaneously (if you are spawning 1000s of small, short-running jobs, other users will appreciate that). Add `%N` to the end of the array range, where `N` is the number of simultaneous jobs to allow. For example
```
--array=100-200%4
``` 
allows only 4 jobs in the array to run simultaneously. 

### Moving to Slurm from Torque

This is mostly just a matter of translating names for batch scripts and environment variables. See our [[wiki page with some tips|Torque to Slurm]].
