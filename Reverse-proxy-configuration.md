# Access reverse proxy configurations

SHL1 no longer forwards to SHL2, it is almost completely inactive.
Therefore configurations are found exclusively on SHL2 in:

```
    /etc/nginx/nginx.conf
    /etc/nginx/proxy-lxc.conf
    /etc/nginx/conf.d/
```

'conf.d' is where the individual websites are configured.

# Access reverse proxy logs

SHL2: `/var/log/nginx`
SHL1: `/var/log/httpd`
