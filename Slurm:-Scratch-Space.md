Some of the nodes in the CPU queue have local SSD drives (Seagate Nytro) that can be used for temporary storage, known as 'scratch' space.

Each of the nodes `c05` to `c10` have 440GB of scratch each, under the `/scratch` directory.

Reading and writing to `/scratch` is much faster than using the `/data` disks, because the drives themselves are faster and because the data doesn't have to travel over the network (this is less of a factor, because the cluster network is very fast). The speed-up can be a factor of 10 or more. 

Scratch is local to each node; in multi-node jobs, tasks running on a given node will only have access to `/scratch` on the same node. Using scratch effectively requires some thought and planning.

### When to use scratch



Codes can benefit from using `/scratch` if they:
 - Do lots of small IO operations on temporary files;
 - Write many intermediate 'restart' files;
 - 

### Using Scratch
