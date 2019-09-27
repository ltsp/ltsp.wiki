In the coming month I will add support for booting LTSP clients from RDB (Rados block devices), which is a block storage layer based on the Ceph redundant distributed storage cluster technology.

Home directories will be mounted via CephFS, which is a fully POSIX compliant network file system based on the same Ceph storage cluster.

# Advantages
* Distributed redundancy 
* Linear scalability
* No single point of failure
* RBD block devices can also be used in KVM, so you can boot up your source image as a VM
* CephFS is fully POSIX compliant, which eliminates certain problems e.g. with gconf which NFS and SSHFS suffer from
* CephFS has no single point of failure (HA built in). The client is aware of all cluster members and connects to them directly. If one goes down, the connection to the others is maintained and the network share remains fully functional.
* CephFS can grow to PetaByte scale. Perfect fit for large organizations like schools or universities.
* Replacing faulty disks is trivial.
* Automatic online fault recovery

# Contact
Please let me know, if you are interested in Ceph support for LTSP: mark@flaneur.tv

I am also interested to hear, what requirements exist in your organisation:
* How many clients?
* Thin or Fat clients?
* How many users?
* How much data storage for home?
* Are you using LTSP cluster feature currently?

I'll continuously update this Wiki page to inform about progress, obstacles and objectives.

My best regards,
Markus