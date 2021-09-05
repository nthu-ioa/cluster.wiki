
## Basic idea

The speedup can be 10x or more. Obviously, this can help codes that spend a lot of time on IO. Codes that don't might still be able to use scratch to improve performance, for example by caching results or reducing the amount of RAM they use.

## Memory Node Scratch

The nodes `m01` and `m02` have ~10TB of scratch space each, on 2 Seagate Nytro 3532 SSDs combined into a single volume.

* `/scratch/u`
* `/scratch/db`

### Memory Node scratch policy.

Free for all. 

## CPU Node Scratch

Each of the nodes `c05` to `c13` has 440GB of local storage space under the `/scratch` directory. This is provided by one SSD drive in each node (Seagate Nytro 1351).

Reading and writing to `/scratch` is much faster than using the `/data` disks. The drives themselves are faster (this is the most important factor), and the data don't have to travel over the network.

Tasks running on a given node will only have access to `/scratch` on the same node. Some planning is required to make good use of scratch.

### Scratch policy (Please Read!)

Please put your scratch files under your own directory: `/scratch/**username**`. You might need to create this if it doesn't exist.

To help other users, please delete any files you write to scratch as soon as possible (ideally, your script should delete the files it creates as soon as your job completes successfully). If the files you create on scratch have long-term value, you can move them to your `/data` space.

Files on scratch that are not associated with active jobs may be deleted without warning by the administrators to free up space. Unless the disks are nearly full, files on scratch will be deleted automatically when they haven't been accessed for 7 days. If a disk is filling up, files older than 1 day will be deleted.

### When to use scratch

A code might benefit from using `/scratch` if it:
 - does lots of small IO operations involving temporary files (including memory mapping);
 - writes intermediate 'restart' files that are not useful after the calculation is complete;
 - separates IO by MPI task, rather than having all tasks reading/writing a single large file;

Our CPU nodes already have a lot of memory per core, but using scratch space for temporary storage may still help memory-limited codes to use more cores per node.

Advanced users might also consider `\dev\shm` (a shared filesystem in memory) as an alternative to `\scratch`. `\dev\shm` is available on all nodes, up to half the memory on the node or the memory limit of your job (whichever is smaller). If you use `\dev\shm`, please tidy up after your job immediately and carefully.

### Using Scratch

TBD

- Request nodes with scratch in your slurm script;

`#SBATCH --constraint=scratch`

- Set up a scratch directory for your job before it starts;
- Clean up at the end of the job;

You don't *have* to delete all the files associated with a job right away. For example, if you are running the same job many times with different parameters but reading the same large input file each time, it might make sense to keep that file on `\scratch` for a while. 

Slurm `sbcast` command.