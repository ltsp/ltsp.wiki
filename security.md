# Security

This page centralizes how-to guides and discussions related to security for LTSP.

## Discussions

### Access to the bootloader shell

LTSP default configuration gives access to the iPXE shell to your user in the same way you can get a grub shell in Ubuntu or other distributions. Access to the bootloader shell can be exploited to get **root access on the LTSP client** (using systemd debug shell for example). See [Disable the iPXE shell](#disable-the-ipxe-shell) to disable access to the bootloader shell.


## How-to

### Disable the iPXE shell
If you use the default LTSP iPXE menu, you can disable the iPXE shell by adding these lines in the server section of [ltsp.conf](https://ltsp.org/man/ltsp.conf/).

```ini
[server]
POST_IPXE_HIDE_CONFIG="sed '/--key c/d' -i /srv/tftp/ltsp/ltsp.ipxe"
POST_IPXE_HIDE_SHELL="sed '/--key s/d' -i /srv/tftp/ltsp/ltsp.ipxe"
```