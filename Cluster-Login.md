To connect to the cluster:

1. Contact Kuo-Chuan or Andrew to request an account and password
1. Run `ssh -XY your_account_name@fomalhaut.astr.nthu.edu.tw`

You should see this screen:
```
********************************************************

______                    _ _                 _
|  ___|                  | | |               | |
| |_ ___  _ __ ___   __ _| | |__   __ _ _   _| |_
|  _/ _ \| '_ ` _ \ / _` | | '_ \ / _` | | | | __|
| || (_) | | | | | | (_| | | | | | (_| | |_| | |_
\_| \___/|_| |_| |_|\__,_|_|_| |_|\__,_|\__,_|\__|

    ------------------------------------------

    Computational Explosive Astrophysics Group
        Institute of Astronomy, NTHU, Taiwan

         Web: https://kuochuanpan.github.io

    ------------------------------------------
  Unauthorized access to this machine is prohibited
  Press <Ctrl-D> if you are not an authorized user
  @K.-C. Pan 2019.01.21
-------------------------------------------------------
```
3. Type your password now
4. (only the first time) Change your password by typing the command `passwd`
5. Enjoy coding!

*NOTE*: to protect against hacking attempts, your IP address will be banned if you fail to log on 5 times in a short period. If this happens, contact an administrator.

You can also log in using [[ssh keys|SSH Keys]].

### Timeouts and SSH shortcut

If you experience frequent timeouts, try adding the following to the top of your `~/.ssh/config` file:
```
Host *
ServerAliveInterval 10
ServerAliveCountMax 120
```
(this extends the timeout interval for all Hosts defined in your `.ssh/config`. If you prefer, you can create an entry for fomalhaut only:

```
Host fomalhaut
HostName fomalhaut.astr.nthu.edu.tw
User {your username here}
```
and add the two lines above.

The `Host` and `HostName` lines allow you to connect by typing `ssh fomalhaut` rather than `ssh user@fomalhaut.astr.nthu.edu.tw`.

