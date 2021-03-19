## The problem

If you have a LTSP setup where the clients are Raspberry Pi running Raspberry Pi OS (raspios), from one time to ahother you will need to update software or install programs for the RPis.

Reading [the raspios clients installation page on LTSP site](https://ltsp.org/docs/installation/raspios/), you'll find that there are _two modes_ of RPi operation:
 - A LTSP mode netbooting, in which the / folder of the booted RPi is temporary, so any system modification like updates or package installation will _disappear_ after a reboot.
 - And `NFS_RW` operation modes, in which all changes (package installation, updates...) are made to the raspios chroot, so in subsequent reboots those changes are available from the booted RPi clients.

So it is mandatory that for changes to take effect in subsequent boots, all raspios software related changes involving changes not it /home/user folders (software installing mainly) are done under NFS_RW mode. If you don't do this way, you will find that your freshly installed applications would not be available on next boot!!

In the raspios clients installation page mentioned above, there are instructions for switching from one mode to another.

#### To NFS_RW

You will need to export the NFS root in read write mode:

```echo '/srv/ltsp/raspios  *(rw,async,crossmnt,no_subtree_check,no_root_squash,insecure)' >/etc/exports.d/ltsp-raspios.exports
exportfs -ra

ltsp image

```

#### To LTSP mode

First we change the kernel

```echo 'ip=dhcp root=/dev/nfs nfsroot=192.168.67.1:/srv/ltsp/raspios,vers=3,tcp,nolock init=/usr/share/ltsp/client/init/init ltsp.image=images/raspios.img console=serial0,115200 console=tty1 elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles modprobe.blacklist=bcm2835_v4l2' >/srv/ltsp/raspios/boot/cmdline.txt```

and then we create the raspios image:
```
ltsp image raspios --mksquashfs-params='-comp lzo'
```

Going back and forth from NFS_RW to LTSP mode is a little messy, but fortunately there is a simpler solution.

## The solution

It turns out that there is an option for `ltsp.conf` which makes possible to set one or more RPi as _administrative_, so they are able to modify the system and keep the changes in `/srv/ltsp/raspios`, so subsequent boots will enjoy the new software or configuration.

This option is not documented at [the ltsp.conf page at ltsp.org](https://ltsp.org/man/ltsp.conf/), but fortunately some time ago the main developer answered that by IRC [here](https://irclogs.ltsp.org/?d=2021-03-18) and [here](https://irclogs.ltsp.org/?d=2021-03-19) and [**mostly here**](https://irclogs.ltsp.org/?d=2020-03-03)

The option is called `ADMINISTRATIVE_CLIENT` and if set to 1 in `ltsp.conf` enables administrative clients (i.e. clients with, say so, _root abilities_). This can be achieved in two different ways

 - Setting it for a single client. In this case, you have to set it under a MAC tag in `ltsp.conf`, and only that RPi will be *always _administrative:_*
 ```
ltsp.conf
# MAC address, IP address, or hostname sections can be used to apply settings
# to specific clients.
[b8:27:eb:4f:15:95]
ADMINISTRATIVE_CLIENT=1
```

 - Or you can set it under the `[clients]` section of `ltsp.conf`:

```
ltsp.conf
# In the special [clients] section, parameters for all clients can be defined.
# Most ltsp.conf parameters should be placed here.
[clients]
ADMINISTRATIVE_CLIENT=1
```
In this case *all the newly booted RPi will be _administrative_*, what is not desirable, but the advantage is that when you set it, the next booted RPi would behave as administrative and you can just comment the `ADMINISTRATIVE_CLIENT` line to return to the normal status, and ther is no need for tracking RPi MAC adresses at all.

#### Finishing it all

Just remember to 
`ltsp image` whenever you make any changes to the raspios software and/or
`ltsp initrd` whenever you mess with users in the server.

### *Thanks @alkisg for your kind support*