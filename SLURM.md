The batch queue system on our cluster is called SLURM. This manages the resources allocated to jobs running on the compute nodes.

### Other examples / tutorials

* https://helpdesk.strw.leidenuniv.nl/wiki/doku.php?id=slurm_tutorial

### Basic commands

Inspect the state of the queues: `squeue`

```bash
fomalhaut> squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
               173       mem      zsh apcooper  R   15:57:57      1 m01
```

Keywords: jobs have a JOBID and NAME. They run on PARTITIONS. Partitions are groups of NODES.

Submit a job script: `sbatch my_job.sh`

See `sbatch --help` or `srun --help` for the options to request different resources.

Kill a job using its job ID: `scancel 12345`

### Interactive jobs

The important things are: use a single node, get a terminal with `--pty`, start a shell (zsh in these examples).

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

```
#SBATCH --array=1-10
#SBATCH -o job.%A.%a.out
#SBATCH -e job.%A.%a.err
```

Each instance of the job will have `$SLURM_ARRAY_TASK_ID` set individually (in this example, from 1 to 10).

### Moving to Slurm from Torque

This is mostly just a matter of translating names for batch scripts and environment variables. See our [[wiki page with some tips|Torque to Slurm]].
