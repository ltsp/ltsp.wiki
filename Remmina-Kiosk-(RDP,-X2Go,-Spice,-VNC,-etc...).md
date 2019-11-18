Work in progress...
***

Example RDP using remmina apt-get install arctica-greeter

`sudo nano /etc/ltsp/remrdp`
```
#!/bin/bash
x-window-manager &
        xset s off         # don't activate screensaver
        xset -dpms         # disable DPMS (Energy Star) features.
        xset s noblank     # don't blank the video device
        /usr/bin/remmina /etc/ltsp/connect.remmina
/sbin/poweroff
```

`sudo nano /etc/ltsp/connect.remmina`
```
sample remmina profile
```
