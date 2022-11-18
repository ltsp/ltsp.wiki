A LTSP user, Markus, has created a fork of LTSP that enables booting clients from RBD (Rados Block Devices), a block storage layer based on the Ceph redundant distributed storage cluster technology.

This allows for home directories to be mounted via CephFS, which is a fully POSIX compliant network file system based on the same Ceph storage cluster.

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

# Status

Markus has used LTSP/RBD on a production system successfully for a number of years but his patches were not merged into LTSP. It would seem the primary reason was that the main LTSP developer (AlkisG) doesn't have the time and/or resources to properly test and integrate Markus' patches. As a result, there is currently no real documentation for configuring LTSP/RBD beyond following Markus' comments in the closed [github RBD pull request](https://github.com/ltsp/ltsp/pull/50) and you would need to use his now quite outdated LTSP fork.

AlkisG said he would consider merging RBD support if there was more interest or if he was sponsored to do the work required to integrate the patches to his satisfaction.

# Contact
Please let Markus know if you are interested in Ceph support for LTSP: mark@flaneur.tv

What requirements exist in your organisation:

* How many clients?
* Thin or Fat clients?
* How many users?
* How much data storage for home?
* Are you using LTSP cluster feature currently?