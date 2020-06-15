If I want to remove x86_64.img (chrootless image) I would do the following;

Remove images
`cd /srv/ltsp/images`
`sudo rm x86_64*`

Update iPXE menu
`sudo ltsp ipxe`