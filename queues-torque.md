# Old instructions for Torque

Kept for reference...

## Submitting jobs

All computation jobs have to be submitted through the `qsub` command. Direct ssh to compute nodes is prohibited.  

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