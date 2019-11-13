/etc/ltsp/ltsp.conf

`# Create a user that is local to the client, so that authentication/SSHFS/NFS aren't needed:`
`PRE_INIT_KIOSK_USER="mkdir -p /run/home && useradd --base-dir=/run/home --comment='kiosk user' --create-home --shell=/bin/bash --system kiosk"`

`# Enable autologin for that user:`
`AUTOLOGIN=kiosk`
`RELOGIN=kiosk`

`# Create an appropriate session in /etc/ltsp, then symlink it:`
`POST_INIT_XFREERDP_SESSION="ln -s /etc/ltsp/xfreerdp.desktop /usr/share/xsessions/xfreerdp.desktop"`

`# And set it as the default session of this user:`
`POST_INIT_KIOSK_DMRC='printf "[Desktop]\nSession=xfreerdp\n" > /run/home/kiosk/.dmrc'`

I used this /etc/ltsp/xfreerdp.desktop:

`[Desktop Entry]`
`Name=XTERM`
`Comment=This session just runs an XTERM`
`Exec=xterm`
`TryExec=xterm`
`Icon=xterm`
`Type=Application`
`DesktopNames=XTERM`
`Keywords=launch;XTERM;desktop;session;`

`ltsp initrd`