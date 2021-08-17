:warning: This page is still being written. Please get in touch with the admins if you have any questions about the topics on this page.

### Launching MPI Jobs

Like all jobs on the cluster, MPI jobs should be submitted to the Slurm batch queue using `sbatch`. The Slurm environment and the commands to start the job should be provided in a shell script. See our page on Slurm for more details.

For MPI jobs, the batch script needs to contain three things:

1. A set of sbatch directives to allocate cluster resources for the job in a way that MPI can use efficiently;
2. Environment variables and modules that configure the MPI environment;
3. A job command line that starts your computation using an MPI-aware job controller (`mpirun` or `srun`).

The following sections walk through these three topics.

#### SBATCH directives for MPI jobs

#### MPI environment variables

#### The job command line

There are two ways to launch MPI jobs on the cluster:

1. Using `mpirun`
2. Using `srun`

For the time being, on our cluster, the correct choice depends on how you compiled your code. The bottom line is:

1. Use `mpirun` if you compiled your MPI code yourself using the MPI libraries on the cluster;
2. Use `srun` if you are using a code that has already been compiled with different MPI libraries, **including python with the `mpi4py` module** or any code you have installed via the `conda` package manager. 

#### `mpirun` options for MPI

#### `srun` options for MPI


### FAQs

##### Q. For serial jobs we always use `srun`. What is the difference between `srun` and `mpirun`?

Essentially there isn't a big difference. 

`mpirun` is a job-launching code that creates an environment for processes running on a cluster of machines to talk to each other using the MPI protocol. It is independent of batch job systems Slurm. 

`srun` is an all-purpose job controller for jobs launched under Slurm. It works for serial and parallel jobs. Setting up the 'plumbing' to connect tasks on different machines is very similar to what `mpirun` does, but `srun` also does some extra work to implement the resource management and job control in Slurm.

If everything was set up on our cluster correctly, `srun` would completely replace `mpirun`. However, everything is not set up perfectly, yet. Rhe current configuration on our cluster is such that `srun` will fail to launch codes that have been compiled with the libraries provided by `module load openmpi`. Since most codes that are run on the cluster will be linked with those libraries, they have to be started with `mpirun` (that `mpirun` command itself is provided by our `openmpi` module).  There is little or no difference in terms of functionality and performance.

However, we have found that at least some MPI-capable codes built by the `conda` package manager (specifically those that use Python's `mpi4py` library) will not run if they're launched by our cluster `mpirun`, but run fine when launched by `srun`. We're still investigating exactly why this is the case.

In future, the system will be configured in such a way that `srun` will be the only option.

##### Q. What if I wrote my own python code using the `mpi4py` python package? Should I use `mpirun` or `srun`?

If you installed `mpi4py` using `conda`, probably `srun`, because the codes will still be linked to MPI `C` libraries from conda. If you installed `mpi4py` using pip (or built it yourself), it may be linked to our cluster MPI libraries, in which case you'll probably need `mpirun`. 
