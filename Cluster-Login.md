To connect to the cluster:

1. Contact Kuo-Chuan or Andrew to request an account. We will then send you a temporary password. 

_Please tell us what username you prefer. You are free to choose. 3-8 characters is standard. If you have no preference, we suggest your initials followed by your surname (e.g. `apcooper`, `kcpan`). We suggest something fast to type (you will have to type it a lot) and sensible (it will be visible to everyone)._

2. In a terminal, run `ssh your_account_name@fomalhaut.astr.nthu.edu.tw`

You should see this screen:
```
  ______                    _ _                 _
  |  ___|                  | | |               | |
  | |_ ___  _ __ ___   __ _| | |__   __ _ _   _| |_
  |  _/ _ \| '_ ` _ \ / _` | | '_ \ / _` | | | | __|
  | || (_) | | | | | | (_| | | | | | (_| | |_| | |_
  \_| \___/|_| |_| |_|\__,_|_|_| |_|\__,_|\__,_|\__|

      ------------------------------------------

         Institute of Astronomy, NTHU, Taiwan

    -------------------------------------------------
    Unauthorized access to this machine is prohibited
    Press <Ctrl-D> if you are not an authorized user
    -------------------------------------------------
```
3. Type your temporary password now
4. (only the first time) Change your password by typing the command `passwd` and follow the instructions.

_Please use a memorable password of at least 7 characters, including upper and lowercase letters and numbers (and symbols like !#$%^&* too, if you can). Avoid dictionary words and obvious number sequences like 12341234._

5. Enjoy coding!

:warning: Our system is under constant attack from hackers that try to guess passwords by brute force. To protect against those attacks, your IP address will be banned if you fail to log on 5 times in a short period. If this happens, contact an administrator.

You can also log in using [[ssh keys|SSH Keys]].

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
