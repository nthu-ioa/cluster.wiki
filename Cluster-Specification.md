## Summary

The CICA cluster is a memory-intensive system optimized for mid-scale research computing, data analysis and the development of astronomical HPC codes in preparation for production runs on larger supercomputers. It comprises 1536 logical cores over 17 parallel computing nodes with 2GB RAM/core, a further 160 logical cores in 2 dedicated shared-memory nodes with 2.3TB RAM, and a further 312 cores in 4 specialized nodes with access to 16 GPUs and 0.9TB of RAM. All nodes are connected with a 100Gb/s Infiniband interconnect and have access to 1.3PB of storage, include a 0.8PB Lustre parallel filesystem.

In December 2022, the cluster will be upgraded with an extra 480 logical cores, a third shared-memory node with 2TB of RAM, and 0.2TB of additional Lustre storage.

## Nodes

* Head node `fomalhaut`: 2 Intel Xeon Silver 4110, 16 cores, 200G RAM.
* Memory Nodes: 
  * `m01` (1024 GB RAM), `m02` (1280 GB RAM)
    * 2 Xeon Gold 6248 2.5GHz CPUs with hyperthreading: 80 logical cores (2x20 physical cores) per node
    * 10TB of SSD [scratch space](https://github.com/nthu-ioa/cluster/wiki/Scratch-Space) per node
  * `m03` (2015 GB RAM)
    * 2 Xeon Gold 6354 3.0GHz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
* Compute nodes: 
  * 22 nodes in total, 3 groups.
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
  * `c18` to `c22` 
    * 2 Xeon Gold 6324 2.8GHz CPUs with hyperthreading: 96 logical cores (2x24 physical cores) per node
    * 256 GB of RAM per node (2.3 GB per logical core)
    * Total 240 physical cores, 1.3TB RAM
  * *Over all cpu nodes*, 2016 logical cores with ~2GB/core (5.3TB total).
* GPU nodes: 
  * `g01`-`g03`
     *  2 Xeon Gold 6140 2.3GHz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
     * `g01`, `g02`: 2 GTX-2080-ti GPUs, 128GB RAM per node
     * `g03`: 4 GTX-2080-ti GPUs, 384 GB RAM
  * `g04`
    * 2 Xeon Gold 6248R 3.0GHz CPUs with hyperthreading: 96 logical cores (2x24 physical cores) per node
    * 8 GTX-3080 GPUs, 256 GB RAM
  * Total 156 physical cores, 896GB RAM
* Storage: 
  * `/cluster` (including home): 96TB RAID6 (6Gb/s Seagate IronWolf)
  * `/data`: 160TB RAID6 (6Gb/s Seagate IronWolf)
  * `/data1`: 240TB RAID6 (6Gb/s Seagate IronWolf Pro)
  * `/data2`: 160TB RAID6 (6Gb/s Seagate IronWolf Pro)
  * `/lfs/data`: 800TB ZFS Lustre (6 OSTs, each 6 Gb/s Seagate Exos; 1 MDT Seagate Nytro SSDs)
* Interconnect: Mellanox EDR Infiniband (100 Gb/s)

## Operating System

Centos 7.6