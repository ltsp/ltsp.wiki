From [Discussion #796 Answer](https://github.com/ltsp/ltsp/discussions/796#discussioncomment-5058019
).
 
To add a user to a `dialout` group, make the following entry in `ltsp.conf`.

```conf
[clientes]
POST_SERVICE_DIALOUT="section_dialout"

[dialout]
echo "*; *;*; Al0000-2400;dialout" >> /etc/security/group.conf
echo "auth     optional        pam_group.so" >> /etc/pam.d/common-auth
```

See `man group.conf` for the format of `group.conf`.
