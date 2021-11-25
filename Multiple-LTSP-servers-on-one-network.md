# Multiple LTSP servers on one network

This guide describes how to configure multiple LTSP servers to operate co-operatively on the same subnet. You may want to do this to configure an LTSP server per lab (thus allowing multiple epoptes admins) or you may be testing a new LTSP server before bringing it into production use.

When you have two or more LTSP servers sharing the same subnet then the LTSP clients will start randomly from whichever server responds first. This can lead to clients being assigned to the wrong LTSP server / epoptes administrator. To prevent this we need to define which client belongs to which server, based on their MAC address, following the procedure below:

## Configuring the first LTSP server

The following instructions presume you only have one LTSP server active. Boot the workstations you want to control with the currently active server then enter the following commands to create and open the appropriate configuration files:

```
cd /etc/dnsmasq.d
sudo mkdir dhcp-hosts
sudo touch local.conf dhcp-hosts/lab1.csv
sudo chgrp sudo local.conf dhcp-hosts/lab1.csv
pluma local.conf dhcp-hosts/lab1.csv
```

In `/etc/dnsmasq.d/local.conf`, enter the following:

```
dhcp-hostsfile=/etc/dnsmasq.d/dhcp-hosts
dhcp-ignore=tag:!lab1
```

In `/etc/dnsmasq.d/dhcp-hosts/lab1.csv`, add a line for each client including its MAC address, lab and hostname like so:

```
08:00:27:29:13:01,set:lab1,pc01
08:00:27:29:13:02,set:lab1,pc02
```

You can see the MAC addresses for clients within Epoptes by right-clicking on a client and choosing **Information**.

Finally, restart the `dnsmasq` service with the command:

```
sudo systemctl restart dnsmasq
```

## Configuring the second LTSP server

You would configure the second server using the above process but adjust the name of the lab to distinguish it from the other LTSP server and ensure that there are no conflicting MAC addresses with those assigned to other LTSP servers on the network.

Instead of creating a `lab2.csv` file, you can copy the `dhcp-hosts/lab1.csv` and put the following in `/etc/dnsmasq.d/local.conf`:

```
dhcp-hostsfile=/etc/dnsmasq.d/dhcp-hosts
dhcp-ignore=tag:lab1
```

Note the exclamation mark, ie denial, before lab1 is missing so instead of ignoring (dhcp-ignore) clients that are NOT in lab1, it now ignores clients in lab1. With this configuration, all clients except lab1 will start from the second LTSP server.