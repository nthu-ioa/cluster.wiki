## Operating System

Centos 7

## Nodes

* Head node: 16 cores with 48G RAM.
* Memory Nodes: 
  * `m01` (384 GB RAM)
  * `m02` (756 GB RAM)
  * 2 Xeon Gold 6248 2.5GHz CPUs with hyperthreading: 80 logical cores (2x20 physical cores) per node
* Compute nodes: 
  * `c01` to `c04` 
  * 2 Xeon Gold 6140 2.3Ghz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
  * 384 GB of RAM per node (5.3 GB per logical core)
  * Total 144 physical cores, 1.5TB RAM
* GPU nodes: 
  * `g01`, `g02` (2 GTX-2080-ti GPUs, 128GB RAM)
  * `g03` (4 GTX-2080-ti GPUs, 384 GB RAM)
  * 2 Xeon Gold 6140 2.3Ghz CPUs with hyperthreading: 72 logical cores (2x18 physical cores) per node
  * Total 108 physical cores, 640GB RAM
* Storage: 
  * `/cluster` (including home): 96TB with RAID6.
  * `/data`: 160TB with RAID6.
* Interconnect: Mellanox EDR Inifiniband (100 Gb/s)
