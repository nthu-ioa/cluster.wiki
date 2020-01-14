# CICA Cluster

Welcome to the CICA cluster, operated by NTHU IoA.

 * [[Technical description|cluster-spec]] of the cluster

## Software and Environment Modules

Fomalhaut uses Environment Modules ('Modules' for short). With Modules, users can make quick and reversible changes to variables like `PATH` using simple commands. This makes it easy to install different versions of the same software on the cluster and switch between them, without conflicts.

Using modules is straightforward. Modules is also very useful for managing software you build yourself.

### Using Modules

* [Quick reference](https://github.com/kuochuanpan/fomalhaut/wiki/modules-quickref)
* [Quick tutorial for users](https://github.com/kuochuanpan/fomalhaut/wiki/modules-usage)
* [Extra commands and other details](https://github.com/kuochuanpan/fomalhaut/wiki/modules-details)
* [`MODULEPATH` and making your own modulefiles](https://github.com/kuochuanpan/fomalhaut/wiki/modules-modulefiles)
* [List of modules installed on Fomalhaut](https://github.com/kuochuanpan/fomalhaut/wiki/modules-avail)

Official documentation for Modules:
 * https://modules.readthedocs.io/en/latest
 * `man modules` 
 * `man modulefiles`
 
[@apcooper](https://github.com/apcooper) (`apcooper at gapp.nthu.edu.tw`) is happy to help with questions about modules.

## Submitting jobs

Fomalhaut uses Torque as its job scheduler (we will switch to SLURM soon). All computation jobs have to be submitted through the `qsub` command. Direct ssh to compute nodes is prohibited.  

### Queus 

* `-q cpu`: for using CPU nodes
* `-q mem`: for using Memory nodes
* `-q gpu`: for using GPU nodes

### Submit an interactive Job 

`qsub -I -X -N job_name -q cpu -l nodes=1:ppn=8,pmem=24gb,walltime=1:00:00`

### Example Job script

```
   1 #!/bin/bash -x
   2 #PBS -N s60_2d_v
   3 #PBS -l nodes=1:ppn=12
   4 #PBS -l mem=24gb
   5 #PBS -l walltime=12:00:00
   6 #PBS -k oe
   7 #PBS -j oe
   8
   9 n_proc=$(cat $PBS_NODEFILE | wc -l)
  10
  11 module load pgi/18.10
  12 module load openmpi/3.1.4
  13 module load hdf5-parallel/1.8.21
  14
  15 cd $PBS_O_WORKDIR
  16
  17 mpirun -np $n_proc ./flash4
```

## Tutorials
* [Tutorial lectures](https://github.com/kuochuanpan/fomalhaut/wiki/Tutorial-Lectures)
* [Connect to the cluster](https://github.com/kuochuanpan/fomalhaut/wiki/Connect-to-the-Fomalhaut-Cluster)
* [Use Oh-my-zsh shell](https://github.com/kuochuanpan/fomalhaut/wiki/Use-Oh-my-zsh-shell)
* [VIM as your IDE](https://github.com/kuochuanpan/fomalhaut/wiki/Improve-your-VIM)
* [Run FLASH jobs](https://github.com/kuochuanpan/fomalhaut/wiki/Run-FLASH)
* Run gamer2 (w/wo GPUs)
* [Run MESA](https://github.com/kuochuanpan/fomalhaut/wiki/Run-MESA-simulation)
* [Activate your Python environment](https://github.com/kuochuanpan/fomalhaut/wiki/Python)
* [Running remote jupyter lab](https://github.com/kuochuanpan/fomalhaut/wiki/Remote-Jupyter-Server)
* [yt tutorial](https://github.com/kuochuanpan/yt-tutorial)
* [Transfer data from/to fomalhaut](https://github.com/kuochuanpan/fomalhaut/wiki/Data-transfer)
* [Make simulation movies](https://github.com/kuochuanpan/fomalhaut/wiki/Make-movie-from-frames)
* [[GCC Usage|GCC-Usage]]
* [[Installing software (for admins)|Installing-Software-Admin]]
