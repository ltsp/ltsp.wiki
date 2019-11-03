# Chroots

The older LTSP 5 had a tool called `ltsp-build-client` that administrators could use to create chroots, and another tool called `ltsp-chroot` to manage them.

The new LTSP doesn't provide them anymore, as nowadays numerous alternatives to manage chroots exist.

Here's a quick tutorial to create a minimal chroot. Replace `focal`, which is the name of Ubuntu 20.04, with whatever version you prefer.

```shell
cd /srv/ltsp
debootstrap focal focal
chroot focal
apt install --no-install-recommends linux-generic initramfs-tools
echo focal > /etc/hostname
passwd
exit
```

Then put the following line in /etc/exports.d/local.conf:

```shell
/srv/ltsp/focal	*(rw,async,crossmnt,no_subtree_check,no_root_squash,insecure)
```

You might want to restrict "*" there to the server IP so that only kvm has read-write access to that chroot. Then run `exportfs -ra` to export it via NFS. At that point you should be able to boot it with kvm and maintain it without caring about chroot restrictions (bind-mounting directories, prohibiting services from starting etc):

```shell
kvm -m 1024 -nographic -serial mon:stdio -kernel /srv/ltsp/focal/boot/vmlinuz -initrd /srv/ltsp/focal/boot/initrd.img -append "rw root=/dev/nfs nfsroot=192.168.67.1:/srv/ltsp/focal console=ttyS0"
```

Omit `-nographic -serial mon:stdio` and `console=ttyS0` if your server isn't headless. Login as root and install whatever packages you need, for example `apt install ubuntu-desktop`.