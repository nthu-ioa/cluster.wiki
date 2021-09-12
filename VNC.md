:warning: Under construction :warning:


## For Mac

```
#!/bin/zsh
(( vncport = $1 + 5900 ))
echo Tunnel to VNC port $vncport "(:$1)" on fomalhaut
ssh -L $vncport":localhost:"$vncport fomalhaut
```