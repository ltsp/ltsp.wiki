RDP Auto Session
This requires LightDM. Be sure to install it and configure it as the default DM.
`sudo apt install lightdm && sudo ltsp image /`
  
Install default ltsp.conf

`install -m 0660 -g sudo /usr/share/ltsp/common/ltsp/ltsp.conf /etc/ltsp/ltsp.conf`

Edit ltsp.conf

`nano -w /etc/ltsp/ltsp.conf`

Under the `[clients]` section, set these values:
```
# Create a user that is local to the client, so that authentication/SSHFS/NFS aren't needed:
PRE_INIT_KIOSK_USER='mkdir -p /run/home && useradd --base-dir=/run/home --comment="kiosk user" --create-home --shell=/bin/bash --system kiosk'

# Enable autologin for that user:
AUTOLOGIN=kiosk
RELOGIN=kiosk

# Create an appropriate session in /etc/ltsp, then symlink it:
POST_INIT_XFREERDP_SESSION="ln -s /etc/ltsp/xfreerdp.desktop /usr/share/xsessions/xfreerdp.desktop"

# And set it as the default session of this user:
POST_INIT_KIOSK_DMRC='printf "[Desktop]\nSession=xfreerdp\n" > /run/home/kiosk/.dmrc'
LIGHTDM_CONF='user-session=xfreerdp'
```

Edit custom session

`nano -w /etc/ltsp/xfreerdp.desktop`
```
[Desktop Entry]
Name=XTERM
Comment=This session just runs an XTERM
Exec=xterm
TryExec=xterm
Icon=xterm
Type=Application
DesktopNames=XTERM
Keywords=launch;XTERM;desktop;session;
```
Then run
`ltsp initrd`

This doesn't run xfreerdp. It just runs xterm (install it if you don't have it). Then from that xterm, you can play with xfreerdp and its parameters (e.g. xfreerdp /v:server /f /u:''), and once you get this right, just modify the Exec= line in /etc/ltsp/xfreerdp.desktop, and run ltsp initrd to propagate it to the client.

P.S. after you get this going, you may optimize it by running the lighter "nodm" instead of "lightdm"; I can add code in LTSP that makes AUTOLOGIN work in nodm too at that point.