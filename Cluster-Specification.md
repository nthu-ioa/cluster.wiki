## Nodes

* Head node: 2 Intel Xeon Silver 4110, 16 cores, 200G RAM.
* Memory Nodes: 
  * `m01` (1024 GB RAM)
  * `m02` (1280 GB RAM)
  * 2 Xeon Gold 6248 2.5GHz CPUs with hyperthreading: 80 logical cores (2x20 physical cores) per node
  * 10TB of SSD [scratch space](https://github.com/nthu-ioa/cluster/wiki/Scratch-Space) per node
* Compute nodes: 
  * 17 nodes in total, 2 groups.
  * `c01` to `c04` 
    * 2 Xeon Gold 6140 2.3GHz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
    * 196 GB of RAM per node (2.5 GB per logical core)
    * Total 144 physical cores, 784GB RAM
    * 900 GB of SSD [scratch space](https://github.com/nthu-ioa/cluster/wiki/Scratch-Space) per node
  * `c05` to `c17` 
    * 2 Xeon Gold 6240R 2.4GHz CPUs with hyperthreading: 96 logical cores (2x24 physical cores) per node
    * 256 GB of RAM per node (2.3 GB per logical core)
    * Total 624 physical cores, 3.3TB RAM
    * Nodes c05-c13 each have 440GB SSD [scratch space](https://github.com/nthu-ioa/cluster/wiki/Scratch-Space) per node
  * *Over all cpu nodes*, 1536 logical cores with ~2GB/core.
* GPU nodes: 
  * `g01`, `g02` (2 GTX-2080-ti GPUs, 128GB RAM)
  * `g03` (4 GTX-2080-ti GPUs, 384 GB RAM)
  * `g04` (8 GTX-3080 GPUs, 256 GB RAM)
  * `g01`-`g03`: 2 Xeon Gold 6140 2.3GHz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
  * `g04`: 2 Xeon Gold 6248R 3.0GHz CPUs with hyperthreading: 96 logical cores (2x24 physical cores) per node
  * Total 156 physical cores, 896GB RAM
* Storage: 
  * `/cluster` (including home): 96TB RAID6 (6Gb/s Seagate IronWolf)
  * `/data`: 160TB RAID6 (6Gb/s Seagate IronWolf)
  * `/data1`: 240TB RAID6 (6Gb/s Seagate IronWolf Pro)
  * `/data2`: 160TB RAID6 (6Gb/s Seagate IronWolf Pro)
  * `/lfs/data`: 800TB ZFS Lustre (6 OSTs, each 6 Gb/s Seagate Exos; 1 MDT Seagate Nytro SSDs)
* Interconnect: Mellanox EDR Infiniband (100 Gb/s)

## Operating System

Centos 7.3