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

This is different to the standard advice to always start your code with `srun`, because, for MPI jobs, `srun` has to do extra work to set up an MPI environment. This duplicates the work normally done by `mpirun`, with some extra steps to interface with the resource management and job control provided by Slurm.

If everything was set up on our cluster correctly, `srun` would replace `mpirun`. However, the current configuration of the system is such that `srun` will fail to launch codes that have been compiled with the libraries provided by `module load openmpi`. Since most codes run on the cluster will be compiled with those libraries, they have to be started with `mpirun` (which itself is provided by the same `openmpi` module).

We have found that at least some MPI-capable codes built with the `conda` package manager (specifically those that use Python's `mpi4py` library) will not run with the system `mpirun`, but run fine when launched by `srun`. We're still investigating exactly why this is the case.

In future, the system will be configured in such a way that `srun` will be the only option.

#### `mpirun` options for MPI

#### `srun` options for MPI


### FAQs

##### Q. What if I wrote my own python code using the `mpi4py` python package? Should I use `mpirun` or `srun`?

If you installed `mpi4py` using `conda`, probably `srun`, because the codes will still be linked to MPI `C` libraries from conda. If you installed `mpi4py` using pip (or built it yourself), it may be linked to our cluster MPI libraries, in which case you'll probably need `mpirun`. 
