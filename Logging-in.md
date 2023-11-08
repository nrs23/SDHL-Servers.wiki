# Logging in to the servers and containers
## Logging into the servers
You'll need ITS to make you a valid account with sudo access, and then you will need ssh keys registered on the machines to log in. Ask the administrator to deploy the keys (ns23@sussex.ac.uk right now)

If you're off campus you will have to go via 'unix.uscs.susx.ac.uk', you don't need ssh keys  to log into this ( only your regular password),  but you will have to load generate and register ssh keys on this server  to access the SHL servers ( the same way as you would from your local computer).

Server names:
```
    shl1.inf.susx.ac.uk
    shl2.inf.susx.ac.uk
    shl-database.inf.susx.ac.uk
```

## Log into containers from the servers
```
    sudo su # Elevate to root
    lxc list # list containers
    lxc exec queer-heritage-south -- bash # log into container named 'queer-heritage-south'
```

## Log into the containers directly
If you have a valid ssh key installed on the server that your container is running on, then you should be able to ssh in to that container directly when you are on campus. For example if the container has a public name `skadi.inf.susx.ac.uk` then you should be able to log in via:

```
ssh <username>@skadi.inf.susx.ac.uk
e.g.
ssh nrs23@skadi.inf.susx.ac.uk
```

However this will not work from outside the campus intranet.
