I'm trying to present my client with a simple RDP login when the client boots using Ubuntu 19.10 and 18.04.
I have set up the Ubuntu server, and Windows VM using these instructions: https://jphein.com/how-to-install-run-windows-2016-server-desktop-experience-under-kvm-on-ubuntu-with-high-performance-networking-hard-drive-and-display-drivers-then-configure-for-remote-desktop-thin-clients-wit/

Currently I've found 5 possible ways:

1. LightDM Remote Session FreeRDP2
https://github.com/ArcticaProject/lightdm-remote-session-freerdp2
Testing now...

2. Remmina Kiosk Session (Under construction)
https://remmina.org/remmina-kiosk-edition/
This is not working using official remmina PPA for Ubuntu
Filed a bug report here: https://gitlab.com/Remmina/Remmina/issues/2007
Would need to guest autolog and select the correct session anyway using #2.

3. xfreerdp LTSP kiosk session
https://github.com/ltsp/community/wiki/xfreerdp
This is working, but requires lightdm, and some custom scripts. Will work for any client. Remmina, vmware, etc... 

4. ltsp single guest session copied with xfreerdp desktop shortcut
https://github.com/ltsp/community/wiki/Single-guest-session-over-NFS
This requires LightDM.
Presents the user with a full featured desktop with a shortcut of the xfreerdp client. Allows you to customize the desktop easily.  

5. ltsp multiple unique guest sessions
https://github.com/ltsp/community/wiki/Guest-session