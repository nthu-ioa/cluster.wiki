`/cluster/home/username`: small, valuable files, e.g. code.

`/cluster/data/username`: large files, output of compute jobs, log files.

Please avoid writing from the compute nodes to `/cluster/home/`! This slows down everyone else's access, both to the network and to the disk.