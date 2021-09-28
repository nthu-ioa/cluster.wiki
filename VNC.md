:warning: Under construction :warning:

This page explains:

1. How to set up VNC, and how to start and stop VNC sessions
2. How to connect from another computer to a VNC session on fomalhaut

## 1. Setting up VNC (one-time only)

If you haven't used VNC before, follow these steps on fomalhaut. You only need to do this once. This also serves as a tutorial for starting and stopping VNC sessions.

#### 1. Set a VNC password

Run `vncpasswd`. You will be guided through the steps to set your VNC password.

#### 2. Start VNC server to create the default configuration files

Run the `vncserver` command, which starts a new VNC session with default options. You will see output like the following, with your username instead of `sika`. You may see extra output about `.Xauthority` or needing to use a different port. Just ignore that.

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

The files are:

* `passwd`: your encrypted VNC password, created by `vncpasswd`
* `config` and `xstartup`: VNC configuration files. We will edit `xstartup` in the next step.
* `fomalhaut:1.log` and `fomalhaut:1.pid`: log files associated with a running VNC session.

Because you ran `vncserver`, you have an active VNC session running. This will stay running even if you log out of your shell on fomalhaut. To see a list of running sessions, use `vncserver -list`.

```
[sika@fomalhaut .vnc]$ vncserver -list

TigerVNC server sessions:

X DISPLAY #     PROCESS ID
:1              28438
````

VNC sessions are identified by their display port number. In the example above, the display port number is 1. To stop a running VNC session, use `vncserver -kill` with the display port number, like this:

```
[sika@fomalhaut .vnc]$ vncserver -kill :1
Killing Xvnc process ID 28438
```

Do that now to stop your running VNC session, and move on to the next step.

#### 3. Configuring VNC

Edit the file `$HOME/.vnc/xstartup`. The automatically created version looks like this:

```
#!/bin/sh

unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
/etc/X11/xinit/xinitrc
# Assume either Gnome or KDE will be started by default when installed
# We want to kill the session automatically in this case when user logs out. In case you modify
# /etc/X11/xinit/Xclients or ~/.Xclients yourself to achieve a different result, then you should
# be responsible to modify below code to avoid that your session will be automatically killed
if [ -e /usr/bin/gnome-session -o -e /usr/bin/startkde ]; then
    vncserver -kill $DISPLAY
fi
```

The `config` file does not need to be edited. It can be used to set default values for the command line options to `vncserver`, if needed.

## 2. Using VNC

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

### Connecting to a VNC session

First create a ssh-tunnel from your local machine to the port `TUNNELPORT = 5900 + $VNCPORT` on fomalhaut. In this example, `VNCPORT = 106`, so `TUNNELPORT = 6006`. You can write a shell script like the following that takes the vnc port as an input and opens the tunnel.

```
#!/bin/zsh
(( vncport = $1 + 5900 ))
echo Tunnel to VNC port $vncport "(:$1)" on fomalhaut
ssh -L $vncport":localhost:"$vncport fomalhaut
```

Then, use a VNC viewer on your local machine to connect to `localhost:$TUNNELPORT`. 

## More VNC advice 

### VNC Viewers For Linux

Install a VNC viewer client on your local machine (for example, [TightVNC](https://www.tightvnc.com/download.php) or [TigerVNC](https://tigervnc.org/)). The command to connect to the VNC server will probably be called `vncviewer`, but how exactly to use it will depend on which client you installed.

### VNC Viewers For Mac

Use the built-in OSX app "Screen Sharing". The usual Linux clients can be installed through Homebrew, but they will have problems with scaling on retina displays (e.g. VNC screen will occupy 1/4 of the real screen).

### VNC Viewers For Windows

You are on your own. Try the TightVNC link above. Hopefully the information above is sufficient. If you have to do anything else, please add some comments here to help others.



