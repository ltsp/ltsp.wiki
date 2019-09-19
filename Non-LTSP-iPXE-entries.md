## Ubuntu isos without LTSP mode:
To netboot Ubuntu isos without LTSP mode, run the following commands:

```shell
mkdir /srv/ltsp/cdrom
mount -o loop,ro ubuntu-12.04.5-desktop-i386.iso /srv/ltsp/cdrom
ltsp kernel cdrom
```

And create the following iPXE entry:

```shell
:cdrom
set cmdline root=/dev/nfs nfsroot=${srv}:/srv/ltsp/${img} netboot=nfs boot=casper
kernel /ltsp/${img}/vmlinuz initrd=ltsp.img initrd=initrd.img ${cmdline}
initrd /ltsp/${img}/initrd.img
boot || goto failed
```

Note at least on 12.04 there's no way to set nfsopts=rsize=32768,wsize=32768 without creating an additional initrd.