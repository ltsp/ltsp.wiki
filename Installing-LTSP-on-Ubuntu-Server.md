# Installing LTSP on Ubuntu Server

## Background

We are going to use **Ubuntu Server 20.04** as the base OS for our new LTSP (Linux Terminal Server Project) server. 20.04 is currently the latest Ubuntu LTS release, supported until at least 2025. I used the server version because the installer has more disk options than the desktop versions of Ubuntu. 

We want to use **mdadm** software RAID and **LVM** volume management for the system disks which gives us more options if we want to adjust the system disks later. Ubuntu Server makes installing Ubuntu with these features much easier. Our plan is to have 2x NVME SSDs using mdadm RAID 1 for the OS disks and then a ZFS RAIDZ2 array of SSDs for the /home directories, but I've yet to look into the ZFS/NFS bit.

Our current LTSP server was installed using Dell PERC hardware RAID 1 for the system disks which has the drawbacks of tieing those disks to that controller type/model but more significantly it fails to boot from the second disk when you remove the first. These won't be issues using mdadm software RAID and disabling any hardware RAID.

After installing Ubuntu Server (there are plenty of guides that cover installing US with mdadm and LVM), booting up and doing the updates you'll want to fix the **A start job is running for wait for network to be configured** issue. 

## Fixing Ubuntu Server's boot time

**A start job is running for wait for network to be configured** is an oddly-worded message you are likely to encounter booting a Ubuntu server installation when Ubuntu is trying to configure unconnected network adapters.  This can delay your boot time by 90 seconds or more and it is still a common issue in 20.04 at the time of writing but you can run:

```
$ sudo systemctl disable systemd-networkd-wait-online.service
```

to disable the wait-online service to prevent the system from waiting on a network connection and:

```
$ sudo systemctl mask systemd-networkd-wait-online.service
```


to prevent the service from starting if requested by another service.


## Remove Ubuntu Server packages

Before we install the packages required for LTSP, first we will remove the Ubuntu server packages we don't want:

```
$ sudo apt remove bcache-tools btrfs-progs cloud-guest-utils cloud-initramfs-copymods cloud-initramfs-dyn-netconf xfsprogs lxd-agent-loader open-iscsi open-vm-tools
```

snapd is trickier to remove, [see this guide for instructions.](https://github.com/ltsp/community/wiki/Client-Choices-and-Performance) You can shave almost 1 GB off your LTSP image size and make apps load faster by disabling snapd.

## Install packages required for a LTSP Ubuntu desktop

We have a long list of packages required for our production LTSP image but you can install enough to get a basic desktop with something like:

```
$ sudo apt install nvidia-driver-440 mate-desktop-environment mate-tweak
```

Add **ubuntu-desktop** to install the standard Ubuntu GNOME 3 desktop and/or **xubuntu-desktop** to install the XFCE desktop.

After installing at least one desktop environment, the nvidia driver (if required) and any other needed software you should reboot your LTSP server and test logging into it before following the LTSP installation instructions and creating a new LTSP image.