## Storage and I/O

### Storage space

Users are allocated space under `/cluster/home` (for code and other important small files with light, infrequent I/O) and `/data` (for large files and heavy I/O). 

These directories are hosted on separate volumes. `/cluster/home` is directly attached to our login node. `/data` is provided by a separate storage server.

Eventually, `/cluster/home` will have a secure automatic backup and enforced quota. Neither of these are in place yet.

There are no plans to provide automatic backups or enforce quota on `/data`.

### Large data transfers

Log on to `s01`. Do not run anything apart from data management jobs on `s01`. If you crash this node the consequences will be serious.

### Symbolic Links

For convenience, many users like to create a symbolic link of the form `/cluster/home/me/data -> /data/me`. This is mostly harmless.

However, please avoid the following:

* Writing to your `/data` space *through* a symlink under `/home`, particularly from I/O-intensive batch jobs. This creates needless network traffic.

* Making symbolic links to *files*, especially files that you access with frequent heavy I/O through the symbolic link.

* Creating hidden *loops* of symbolic links, especially between `/home` and `/data`; for example linking `/home/me/myproject/data -> /data/me/myproject` and then `/data/me/myproject/scripts -> /home/me/myproject`. The worst loops, of course, *directly* connect symbolic links to each other (do not do that).


**Best practice**: for your own benefit and that of other users, please try to have your compute jobs write directly to (and read directly from) `/data` *only*. The `/home` system is mounted on our login node and is not designed to handle heavy I/O and the associated network traffic. Be aware of 'hidden' writes to (and reads from) `/home` in batch jobs (for example, error logs, core dumps, or temporary cache files). Please direct all such writes/reads to `/data` instead.

**Suggestion**: rather than a symlink under `/home`, consider a shell alias to quickly `cd` to your data space, e.g. `alias cdd='cd /data/me'` and/or an environment variable such as `$DATA = /data/me`.