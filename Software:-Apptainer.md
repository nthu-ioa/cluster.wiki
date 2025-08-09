Apptainer is the open-source successor to Singularity. It can be used to run containerised images that can run on HPC systems using MPI and infiniband (with some care, see below).

See https://apptainer.org/.

We use Apptainer version 1.2.5-1 with Linux Kernel version 3.10.0-1160.

The following links may be useful:
* https://apptainer.org/docs/user/main/mpi.html
* https://apptainer.org/docs/user/main/bind_paths_and_mounts.html
* https://apptainer.org/docs/admin/1.0/installation.html#filesystem-support-limitations

>[!WARN]
>[In particular, if you are using `--overlay`, this does not work on the `/lfs` space; see [[text](https://apptainer.org/docs/admin/1.0/installation.html#lustre-gpfs)](https://apptainer.org/docs/admin/1.0/installation.html#lustre-gpfs).]