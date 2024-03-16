From [Issue #140 comments](https://github.com/ltsp/ltsp/issues/140#issuecomment-661329944).

Docker installation on the LTSP server fails to start on the LTSP client.

To use Docker on LTSP clients, add the following settings to the `/etc/ltsp/ltsp.conf` in `[client]` section.

```conf
FSTAB_DOCKER = "tmpfs /var/lib/docker   tmpfs noatime,nodiratime,x-systemd.wanted-by=docker.service 0 0"
```