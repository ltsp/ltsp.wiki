## About
The goal here is to have a single guest session (user) which is loaded over NFS from an RO mount. The computers `/home` folder are created based on MAC addresses and everything is wiped upon reboot as the NFS mount decides how the guest session should look like.

Everything is saved, even settings, which means that you administer the guest account on the server and don't have to make the changes on every single PC.

In addition, the clients will PXE boot from the server.

## Requirements
- Ubuntu 18.04 MATE (i386 or x64) that will act as the LTSP server
- LTSP 2019
- Client PCs that are PXE booting

## LTSP installation
To install LTSP [visit the installation docs](https://ltsp.github.io/docs/installation/).

## ltsp.conf
Run this to create a .conf file: `install -m 0660 -g sudo /usr/share/ltsp/common/ltsp/ltsp.conf /etc/ltsp/ltsp.conf`

Under the **clients** section, set these values:

```
[clients]
# Specify an /etc/fstab line for NFS home; note this is insecure
# FSTAB_HOME="server:/home /home nfs defaults,nolock 0 0"
##### https://github.com/ltsp/community/issues/47#issuecomment-549017534
POST_INIT_CREATE_DIRS="
mount 192.168.2.4:/home/nfs /mnt
mkdir -p /mnt/$MAC_ADDRESS/home/guest
chown guest:guest /mnt/$MAC_ADDRESS/home/guest
umount /mnt
mkdir -p /etc/guest-template
# This was needed on kernel 4.10 for some reason (not with 5.0):
# sed 's|^Exec=|&/etc/ltsp/ltsp-session |' -i /usr/share/xsessions/*.desktop
"
FSTAB_HOME="192.168.2.4:/home/nfs/$MAC_ADDRESS/home /home nfs defaults,nolock 0 0"
FSTAB_TEMPLATE="192.168.2.4:/home/guest /etc/guest-template nfs defaults,nolock,ro 0 0"
# Autologin on boot and when logging out
AUTOLOGIN="guest"
POST_INIT_ENABLE_EPOPTES_CLIENT="systemctl enable --quiet --root=/ --no-reload epoptes-client"
LIGHTDM_CONF="allow-guest=false"
# In some cases very old client PCs might need longer time to login.
# RELOGIN_TIMEOUT=3
# For some reason dual screens didn't work without this setting
# Dual screens (VGA + DP1)
# POST_INIT_ENABLE_DP1="echo on > /sys/class/drm/card0-DP-1/status"
```

Under the **server** section set this (optional)
```
Makes the ipxe menu show for 5 milliseconds (i.e hide it)
MENU_TIMEOUT="5"
```

## Prepare the guest account
1. Create a new account on the server called "guest"
2. Configure it how you would like it to look
3. Logout

## Rdesktop
I fiddled around with `xfrerdp2-dev`, but never got it to work the way I wanted. If anyone knows how to make desktop shortcuts with `xfreerdp2-dev`, please let me know!

This is what I entered as a .desktop file under `/home/guest`, yours might be different:

```
# LANDSKRONA01
#!/usr/bin/env xdg-open
[Desktop Entry]
Version=1.0
Type=Application
Terminal=true
Icon=computer
Icon[en_US]=computer
Name[en_US]=LANDSKRONA01
Comment[en_US]=Anslut till LANDSKRONA01
Exec=rdesktop 192.168.7.70 -B -b -x 0x81 -P -D -r sound:local -f -k sv -d DOMAIN
Name=LANDSKRONA01
Comment=Anslut till LANDSKRONA01
```

#### Install rdesktop 
As the release in the distro is old, replace it with the latest:

```
wget https://github.com/rdesktop/rdesktop/releases/download/v1.8.6/rdesktop-1.8.6.tar.gz
tar xvzf rdesktop-1.8.6.tar.gz
cd rdesktop-1.8.6/
sudo apt install build-essential libx11-dev libssl-dev
./configure --disable-credssp --disable-smartcard
make
make install
```

## Prepare the NFS mount
1. `sudo mkdir /home/nfs`
2. `sudo nano /etc/exports.d/local.exports`
3. Paste this:
```
/home/nfs	*(rw,async,crossmnt,no_subtree_check,no_root_squash,insecure)
/home/guest	*(ro,async,crossmnt,no_subtree_check,no_root_squash,insecure)
```
4. `sudo exportfs -ra`

5. Create a file with `nano /etc/ltsp/ltsp-session` and paste this
```
#!/bin/bash
rsync -aA --delete /etc/guest-template/ /home/guest/
exec "$@"
```
6. `chmod +x /etc/ltsp/ltsp-session`

## Done

This makes the server /home/guest available in read-only mode in the client /etc/guest-template,
while the /home/guest on the client actually maps to a different server directory for each client, /home/nfs/$MAC_ADDRESS/home

Run these commands and reboot the client:
1. `ltsp image /`
2. `ltsp initrd`
3. `ltsp ipxe`



