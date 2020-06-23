### Python and Slurm

If you are running Python code in a Slurm job, adding the following lines in your `sbatch` script will prevent python packages like numpy, numexpr and numba from creating many more threads than the number of cores you have requested for your job (this example assumes 2 cpus):

```
export OMP_NUM_THREADS=2
export MKL_NUM_THREADS=2
export NUMEXPR_NUM_THREADS=2
export OPENBLAS_NUM_THREADS=2
export VECLIB_MAXIMUM_THREADS=2
```

For python multiprocessing jobs, you typically want multiple tasks with only one cpu/thread per task. However, the packages mentioned above usually assume you have access to all the cores on a machine, even if you have only reserved a few of them with `--cpus-per-task`. 

Creating many more threads than you have CPUs allocated by Slurm will lead to your job running substantially slower, because all the threads will compete for the same limited number of cores. The job statistics reported by sstat/sacct/seff (e.g. MaxRSS) may also be wrong.

See also:
* https://www.mpcdf.mpg.de/services/computing/software/languages-1/python


### Jupyter and Slurm

See [[Jupyter]] page.

### Conda Environments and Slurm

If you want to use a conda environment in your Slurm job, you can source it in your `sbatch` script (after loading modules, but before starting job steps with `srun`)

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

The `#SBATCH --export=NONE` line stops slurm propagating _any_ environment variables from the submitting shell. Slurm does not start a login shell, so you have to explicitly source any shell configuration files that you need to set up your environment. For example, I define custom MODULEPATHs in my `~/.bash_profile`, so I need to `source ~/.bash_profile` in the slurm job script.

