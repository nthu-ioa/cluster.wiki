:warning: Under construction :warning:

### One-time setup

If you haven't used VNC before, follow these steps in order on fomalhaut. You only need to do this part once.

#### Set a VNC password

Run `vncpasswd`. You will be guided through the steps to set your VNC password.

#### Start VNC server to create the default configuration files

Run `vncserver` with no options. You will see something like the following, with your username instead of `sika`. You may see extra output about `.Xauthority` or needing to use a different port. That's fine, just ignore it.

```
[sika@fomalhaut ~]$ vncserver

New 'fomalhaut:1 (sika)' desktop is fomalhaut:1

Creating default startup script /cluster/home/sika/.vnc/xstartup
Creating default config /cluster/home/sika/.vnc/config
Starting applications specified in /cluster/home/sika/.vnc/xstartup
Log file is /cluster/home/sika/.vnc/fomalhaut:1.log
```

A directory `$HOME/.vnc` holds all the configuration and log files related to VNC. Have a look at that directory now:

```
[sika@fomalhaut ~]$ ls ~/.vnc
config  fomalhaut:1.log  fomalhaut:1.pid  passwd  xstartup
```

* `passwd`
* `config` and `xstartup` are configuration files. We will edit them in the next step.


### Starting the server on fomalhaut

Example: `vncserver --geometry 1680x900 :106`

`--geometry` sets the size of the vnc window on the client. The dimensions should be no larger than the those of your client's screen, and maybe a bit smaller (e.g. 1680x900 works OK for a 15" macbook).

You can find the exact dimensions of your display with `xdpyinfo`:
```
> xdpyinfo | grep dim
  dimensions:    1680x1028 pixels (445x272 millimeters)
```

The VNC port number (`:106` in this example) will be used to identify your VNC session. For the rest of these instructions we refer to this as `$VNCPORT`. The actual network port number to communicate with VNC is this number + 5900, so 6006 in this example (see below). 

If your chosen port number is occupied by another program (e.g. someone else's VNC session), it will automatically choose the first empty port stating from `:1` (i.e. `:5901`).

### Connecting to the server

First create a ssh-tunnel from your local machine to the port `TUNNELPORT = 5900 + $VNCPORT` on fomalhaut. In this example, `VNCPORT = 106`, so `TUNNELPORT = 6006`. You can write a shell script like the following that takes the vnc port as an input and opens the tunnel.

```
#!/bin/zsh
(( vncport = $1 + 5900 ))
echo Tunnel to VNC port $vncport "(:$1)" on fomalhaut
ssh -L $vncport":localhost:"$vncport fomalhaut
```

Then, use a VNC viewer on your local machine to connect to `localhost:$TUNNELPORT`.

### VNC Viewers For Linux

Install a VNC viewer client on your local machine (for example, [TightVNC](https://www.tightvnc.com/download.php) or [TigerVNC](https://tigervnc.org/)). The command to connect to the VNC server will probably be called `vncviewer`, but how exactly to use it will depend on which client you installed.

### VNC Viewers For Mac

Use the built-in OSX app "Screen Sharing". The usual Linux clients can be installed through Homebrew, but they will have problems with scaling on retina displays (e.g. VNC screen will occupy 1/4 of the real screen).

### VNC Viewers For Windows

You are on your own. Try the TightVNC link above. Hopefully the information above is sufficient. If you have to do anything else, please add some comments here to help others.



