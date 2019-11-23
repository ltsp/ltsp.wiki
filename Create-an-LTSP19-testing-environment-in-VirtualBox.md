# --CURRENTLY UNDER CONSTRUCTION--

## Goal
Set up a virtual machine to test/explore an LTSP setup on an Ubuntu 18.04 computer. These instruction are specific to using VirtualBox as the VM software, Ubuntu 18.04 Desktop as both the host and guest operating systems and using the "2-NIC" setup. [There are 2 common networking approaches to run LTSP in a classroom, this 2-NIC setup allows for the classroom clients to be isolated from the building's network (the WAN) yet still access its resources.]

##  Overview
Directions are provided below this "Overview" section. Basically you will:
1. Install/Setup VirtualBox software
1. Create the initial virtual machine (VM)
1. Install Ubuntu Desktop
1. Update VM settings
1. Transform the basic Desktop to also be the LTSP server.
1. Create a Client VM
1. Test client

## Instructions
### 1. Setting up VirtualBox
You can install via the Ubuntu repositories, quite adequate for the purposes of this testing:
```
sudo apt update
sudo apt install virtualbox virtualbox-ext-pack
```
There are plenty of good pages out there with ample [explanatory text](https://linuxize.com/post/how-to-install-virtualbox-on-ubuntu-18-04/) explaining how to install virtualbox. 
### 2. Create (virtual) Teacher Computer
1. Launch VirtualBox (eg with the command: 'virtualbox' or use a launcher)
1. Click "New" and follow the steps to create the "virtual computer" on which you'll install Ubuntu Desktop 64 -- the teacher computer (which will server as the LTSP server)

### 3. Install Ubuntu on the Teacher Computer
1. Download & install Ubuntu Desktop, 18.04, 64 bit OS on this 'new computer' (i.e. virtual machine (VM), aka "teacher computer" or LTSP server).

### 4. Update the settings on this VM

### 5. Transform basic Ubuntu install --> LTSP server
1.  Boot, run a few commands & convert Teacher computer to work as an LTSP server.

### 6. Create a Client VM to boot from server
1. This new VM has no storage i.e. it has no hard drive and will serve as a sample client that will boot off of your LTSP server.

### 7. Test new LTSP setup
1. including internet ("WAN") access.