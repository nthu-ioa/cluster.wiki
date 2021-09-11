## Storage and I/O

### Storage space

Users are allocated space under `/cluster/home` (for code and other important small files with light, infrequent I/O) and `/data` (for large files and heavy I/O). 

These directories are hosted on separate volumes. `/cluster/home` is directly attached to our login node. `/data` is provided by a separate storage server.

Eventually, `/cluster/home` will have a secure automatic backup and enforced quota. Neither of these are in place yet.

There are no plans to provide automatic backups or enforce quota on `/data`.

:warning: **There is no backup of any data on the cluster. If you want a backup, you need to make it yourself!** :warning:

### Large data transfers

If you are moving more than 100GB of data:
* Between filesystems on the cluster (e.g. from `/data1` to `/data`)
* Into or out of the cluster

Then do the following:
* Log on to `s01` and issue all data-moving commands from that node;
* Use `rsync` whenever possible (not `scp`, `sftp` or `cp`, even within the cluster; never use `mv` for large transfers)

The reason for using `s01` is that it is connected directly to the disks. Using any other node will result in your data doing an extra round-trip across the network for no good reason. 

Since large transfers may take a long time, you might want to run them under a `screen` session on `s01`.

`rysnc` is the right tool in almost every case. It only copies what it needs to copy, it can be stopped and restarted part-way through a transfer, and it checks that the transfer succeeded. It can compress data and report on its progress. Read about how to use it. 

A typical useful set of `rsync` options is `rsync -avz --partial --progress source dest`. You should know what these options do and whether they are appropriate for you. For internal transfers, `-z` (compression) may not be necessary.

Note that `rysnc` has an option `--bwlimit` to set a maximum bandwidth. Sometimes this will help you as well as other users.

The maximum bandwidth of our connection to the outside world is 1 GB/s, but it is highly unlikely a single off-site transfer will be able to use all of that.

It is an extremely bad idea to use the `mv` command to move large amounts of data within the cluster. If the command doesn't complete (session closes, network glitch etc.) you will lose all your data.

If you want to move massive amounts of data (>10TB) please let the admins know. Please try to run large transfers at times when the network is quiet (nights and weekends).

:warning: Do not run anything apart from data management jobs on `s01`. If you crash this node the consequences will be serious.

### IO best practice

Please keep in mind that job IO happens over the network. The following will waste time, storage space and network bandwidth. Try not to do these things.

* :stop_sign: Using text formats (ASCII files) to store large amounts of data (>10MB).

* :stop_sign: Writing thousands of tiny files.

* :stop_sign: Opening, closing and reopening files repeatedly. These operations take a relatively large amount of time. When you close the file, data in the cache is flushed, reducing the benefit of caching. 

* :stop_sign: Having multiple processes all trying to write to the same file. This can lead to deadlocks and lots of wasted network bandwidth.

Instead:

* :green_circle: Use a binary file format (e.g. numpy npz, FITS, HDF5)

* :green_circle: Group similar data into a single large file (HDF5, FITS etc. can help with this too)

* :green_circle: Keep file handles open, and avoid forcing sync operations unless you really need them.

* :green_circle: Think carefully about IO in parallel/multithread jobs. Consider writing one file per process or having one process designated to handle IO.

**Best practice**: for your own benefit and that of other users, please try to have your compute jobs write directly to (and read directly from) `/data` *only*. The `/home` system is mounted on our login node and is not designed to handle heavy I/O and the associated network traffic. Be aware of 'hidden' writes to (and reads from) `/home` in batch jobs (for example, error logs, core dumps, or temporary cache files). Please direct all such writes/reads to `/data` instead.

### Symbolic Links

For convenience, many users like to create a symbolic link of the form `/cluster/home/me/data -> /data/me`. This is mostly harmless.

However, please avoid the following:

* :stop_sign: Writing to your `/data` space *through* a symlink under `/home`, particularly from I/O-intensive batch jobs. This creates needless network traffic.

* :stop_sign: Making symbolic links to *files*, especially files that you access with frequent heavy I/O through the symbolic link.

* :stop_sign: Creating hidden *loops* of symbolic links, especially between `/home` and `/data`; for example linking `/home/me/myproject/data -> /data/me/myproject` and then `/data/me/myproject/scripts -> /home/me/myproject`. The worst loops, of course, *directly* connect symbolic links to each other (do not do that).


**Suggestion**: rather than a symlink under `/home`, consider a shell alias to quickly `cd` to your data space, e.g. `alias cdd='cd /data/me'` and/or an environment variable such as `$DATA = /data/me`.