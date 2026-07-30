_(See the [[SLURM]] page for general information about the Slurm batch queue system)_ 
***

Slurm job arrays are useful for running many similar instances of a single program. Each instance has a unique 'index' that it can access through environment variables and wildcards in `sbatch` commands. 

Grouping jobs into arrays is more efficient and easier to control than using your own loop to submit multiple individual instances of a jobscript. For example, you can cancel all the jobs at once.

The basic syntax for a 10-element array job is:
 
```
#SBATCH --array=0-9
```
Of course, you could also call `sbatch` as `sbatch --array=0-9`, rather than put this line in the jobscript. The indices can be anything you like, for example:

`sbatch --array=88,99,888,999`

The magic of array jobs is that special environment variables (e.g. `SLURM_ARRAY_JOB_ID`, `SLURM_ARRAY_TASK_ID`) provide the index number of each job to the environment in which it executes. This means you can pass that unique index as an argument to your code. See https://slurm.schedmd.com/job_array.html for details, especially the section "Job ID and Environment Variables".

You can also access the job ID and array index within other `sbatch` commands, using wildcards. For example, to write a separate log file for each element of the array, give the logs unique names as follows:
```
#SBATCH -o job.%A.%a.out
#SBATCH -e job.%A.%a.err
```

`%A` is the job array's master job allocation number (same for all elements).
`%a` is the job array ID (index) number (different for each element).

For the definitions of other wildcards, see "filename pattern" on this page: https://slurm.schedmd.com/sbatch.html.

> [!WARNING]
> Always start small -- test your job arrays by launching 2, 4, 8, 16 ... jobs first; don't just jump straight to launching 2000. Make sure the jobs aren't fighting with each other for resources, starting mutiple threads each, or overloading the filesystem network (in other words, check that each of your array job elements is well-behaved and doesn't run much slower than a single job). 

> [!CAUTION] 
> If your jobs *do* fight for resources or block the IO network, the consequences can be very messy and impact other users. Cleaning up after an out-of-control array job with 100s of elements can be difficult, even for the administrators. 

> [!TIP] 
> You can limit your array jobs to only run a given number of elements simultaneously (this will be much appreciated by other users if you are spawning 1000s of small, short-running jobs that would fill the queue). Add `%N` to the end of the array range, where `N` is the number of simultaneous jobs to allow. For example
```
--array=100-200%4
``` 
allows only 4 jobs in the array to run simultaneously. 

##### See also:

* https://help.rc.ufl.edu/doc/SLURM_Job_Arrays
* https://wiki.rc.ucl.ac.uk/wiki/Example_Submission_Scripts.html#Array_job_script_with_parameters_file_example
