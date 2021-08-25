:warning: This page is still being written. Please get in touch with the admins if you have any questions about the topics on this page.

### About MPI

MPI (Message Passing Interface) is a standard for parallel communication between independent processes, usually over a network. A program can use MPI if it is linked with a software library that provides the standard MPI functions. Our cluster provides one such library, called OpenMPI.

https://mpitutorial.com/tutorials/

Using MPI requires a basic understanding of the hardware in our machines, and how programs are executed on that hardware.

#### Nodes, CPUs, cores and hyperthreads

A node is a computer (metal box with flashing lights on the front and cables coming out of the back) connected to a network. Our cluster has 22 nodes available to run programs.

A CPU is a small expensive square block of silicon wrapped in plastic with lots of metal legs sticking out. Our cluster nodes have 2 CPUs each.

Inside the plastic, each CPU consists of many discrete sub-units etched onto the same block of silicon. Most of the space is taken up with *cores*. Cores are collections of transistors that implement a set of logical instructions (add, multiply, reverse etc.) that can act on the electrons representing numbers in the computer's memory and turn them into other numbers. Programs tell the cores what numbers to pass to which instruction in which order.

A core can do only one job (related set of instructions) at one time. Since our CPUs have 18 (`c01-04`) or 24 (`c05-c17`) cores each, they can do 18 or 24 things at the same time.

Intel invented a technical trick called hyperthreading, the basic outcome of which is that each real-life, physical core can work as two  `logical' cores. This is not a free lunch, because each logical core is slightly slower than the physical core would be on its own. We use hyperthreading on our cluster, so we say that each of our CPUs has 48 (or 36) cores. These are logical cores, not physical cores, but you as a user never need to care about that.

Our nodes each have 2 CPUs, so the total number of (logical) cores per node is 2x48 = 96 (or 2x36 = 72). 

Hyperthreading should not be confused with the 'threads' and 'multithreading' described below. They are not the same. You need to understand threads, but you don't need to understand hyperthreading.

#### Processes and threads

A process is a single instance of a program being executed on a CPU core. It consists of a set of instructions to the core that have to be executed one after another in a particular order. The program is a recipe, the core is the kitchen, and the process is the chef.

A program can split its work into many sub-processes that do different jobs. These are threads.

A simple program usually has only one thread. A complicated program might have thousands.

The operating system (Linux in our case) takes care of deciding which thread can use each core at any give time. This is called scheduling. It can stop threads executing temporarily, to give some time to other more urgent threads (called context switching).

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

Inside your job script, there are two commands that can be used to launch MPI jobs on the cluster:

1. Using `mpirun`
2. Using `srun`

For the time being the correct choice depends on how your code was compiled. The bottom line is:

1. Use `mpirun` if you compiled your MPI code yourself using the MPI libraries on the cluster;
2. Use `srun` if you are using a code that has already been compiled with different MPI libraries, **including python with the `mpi4py` module** or any code you have installed via the `conda` package manager. 

#### `mpirun` options for MPI

#### `srun` options for MPI


### FAQs

##### Q. For serial jobs we always use `srun`. What is the difference between `srun` and `mpirun`?

Essentially there isn't a big difference. 

`mpirun` is a job-launching code that creates an environment for processes running on a cluster of machines to talk to each other using the MPI protocol. It is independent of batch job systems Slurm. 

`srun` is an all-purpose job controller for jobs launched under Slurm. It works for serial and parallel jobs. Setting up the 'plumbing' to connect tasks on different machines is very similar to what `mpirun` does, but `srun` also does some extra work to implement the resource management and job control in Slurm.

If everything was set up on our cluster correctly, `srun` would completely replace `mpirun`. However, everything is not set up perfectly, yet. With our current setup, `srun` will fail to launch codes that have been compiled with the libraries provided by `module load openmpi`. Since most codes that are run on the cluster will be linked with those libraries, they have to be started with `mpirun` (the `mpirun` command itself is provided by our `openmpi` module). There is little or no difference in terms of functionality and performance.

However, we have found that at least some MPI-capable codes built by the `conda` package manager (specifically those that use Python's `mpi4py` library) will fail if they're launched by our cluster `mpirun`, but run fine when launched by `srun`. We're still investigating exactly why this is the case.

In future, the system will be configured in such a way that `srun` will be the only option.

##### Q. What if I wrote my own python code using the `mpi4py` python package? Should I use `mpirun` or `srun`?

If you installed `mpi4py` using `conda`, probably `srun`, because the codes will still be linked to MPI `C` libraries from conda. If you installed `mpi4py` using pip (or built it yourself), it may be linked to our cluster MPI libraries, in which case you'll probably need `mpirun`. 
