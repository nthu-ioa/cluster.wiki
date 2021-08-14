`/cluster/home/username`: small amounts of valuable data, e.g. code.

`/data/username`: large amounts of data, large files, output of compute jobs, log files.

:warning: Please avoid long-running/frequent writes and reads from the compute nodes to `/cluster/home/`! 

Heavy IO traffic to `home` slows down the network and disk access for everyone because it is directly connected to our login node, `fomalhaut`. The `/data` disks have a dedicated server that can handle heavier IO loads without disrupting the rest of the network. Please send the output of your compute jobs, *including logs and other temporary files*, to `/data`.

Some of the compute nodes have fast local [[scratch drives|https://github.com/nthu-ioa/cluster/wiki/Slurm:-Scratch-Space]] for temporary storage that could help to speed up IO-intensive jobs. These are not visible on the network, only on the nodes.

[[See here for more tips and best practice|https://github.com/nthu-ioa/cluster/wiki/User-Policy-and-Best-Practice#storage-and-io]], including what to do when you want to transfer more than 100GB between `/data` disks or into/out of our cluster.