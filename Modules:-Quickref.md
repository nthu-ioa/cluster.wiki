This is just for quick reference -- the details are explained on the other wiki pages about Modules.

# Commands

| Command | Purpose |
| ---- | ---- |
| `module load` / `module unload` | Add / remove module from current environment |
| `module avail` | List available modules |
| `module list` | List loaded modules |
| `module purge` | Unload all modules|
| `module show`, `module help` | Show effect of module and inline documentation from modulefile |

Other commands described in `man module`.

# Environment

`$MODULEPATH` is used to find modulefiles.

# Paths

* Install to `/cluster/software/{module}/{version}/[{toolchain}]/[{flavour}]`. Toolchain and flavour optional.
* Modulefile in `/cluster/software/modulefiles/{module}/{version}`
* Optionally, flavour pseudo-module in `cluster/software/modulefiles/flavour/{module}`

`[{toolchain}]` can be a sequence of directories, for example:
`/cluster/software/hdf5-parallel/1.8.21/gcc--8.3.0/openmpi--3.1.4/`

# Installation (admins only)

Install as `sfw` on head node (unless code *has* to be compiled on compute nodes, e.g. for GPUS).

Edit https://github.com/kuochuanpan/fomalhaut/wiki/modules-avail after installing.
