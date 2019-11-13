I'm trying to present my client with a simple RDP login when the client boots using Ubuntu.
Currently I've found 4 ways:

1. remmina kiosk mode
https://gitlab.com/Remmina/Remmina/issues/2007

2. xfreerdp ltsp guest session
https://github.com/ltsp/community/wiki/xfreerdp

3. ltsp single guest session copied with xfreerdp desktop shortcut
https://github.com/ltsp/community/wiki/Single-guest-session-over-NFS

4. ltsp multiple unique guest sessions
https://github.com/ltsp/community/wiki/Guest-session

I'll start exploring the options:

1. Filed a bug report here: https://gitlab.com/Remmina/Remmina/issues/2007
2. Talking to Alsig here: https://github.com/ltsp/community/issues/48
3. Having the same issues of sessions not being called. 