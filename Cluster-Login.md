To set up your account and connect to the cluster for the first time, see [this page](https://github.com/nthu-ioa/cluster/wiki/Cluster-Login--(First-Time)).

Once your account is set up, connect to the cluster using: `ssh your_account_name@fomalhaut.astr.nthu.edu.tw`

:warning: Our system is under constant attack from hacking bots trying to guess passwords. To protect against those attacks, your IP address will be banned if you fail to log on 5 times in a short period. If this happens, contact an administrator.

### SSH keys

Using SSH keys to log in (rather than just typing your password) makes your connection more secure.  We prefer everyone to use SSH keys if possible. See [[our guide to setting up ssh keys|SSH Keys]].

### SSH configuration

You can customize ssh connections to individual hosts by adding entries in `~/.ssh/config` file. For example, to define a shortcut to connect to fomalhaut, define a Host called fomalhaut by adding the following lines:
```
Host fomalhaut
HostName fomalhaut.astr.nthu.edu.tw
User your_username_here
```
After adding these lines, you can connect by typing `ssh fomalhaut`, which is much shorter than `ssh user@fomalhaut.astr.nthu.edu.tw`.

Note that `~/.ssh/config` must have restricted write permissions: `chmod 644 ~/.ssh/config`.

### Timeouts

If you experience frequent timeouts, define a Host in `~/.ssh/config` as above and add the following two lines:
```
ServerAliveInterval 10
ServerAliveCountMax 120
```

If you prefer, you can extend the timeouts for *all* hosts in your `~/.ssh/config` by adding these lines to a generic host, as follows:
```
Host *
ServerAliveInterval 10
ServerAliveCountMax 120
```
