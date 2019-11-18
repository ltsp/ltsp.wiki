What is netboot.xyz?
netboot.xyz is a convenient place to boot into any type of operating system or utility disk without the need of having to go spend time retrieving the ISO just to run it. iPXE is used to provide a user friendly menu from within the BIOS that lets you easily choose the operating system you want along with any specific types of versions or bootable flags.

https://github.com/antonym/netboot.xyz

Download 
https://boot.netboot.xyz/ipxe/netboot.xyz.kpxe, and in your /src/tftp/ltsp/ directory. 
```
sudo -i
cd /srv/tftp/ltsp
wget https://boot.netboot.xyz/ipxe/netboot.xyz.kpxe
nano -w ltsp.ipxe
```
Add under "Other options:"
```
item --key n netboot.xyz          Install an OS using netboot.xyz
```
Add before ":memtest"
```
:netboot
chain --autofree https://boot.netboot.xyz
goto start
```
