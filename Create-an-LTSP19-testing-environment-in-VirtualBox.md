# --CURRENTLY UNDER CONSTRUCTION--

## Goal
Set up a virtual machine to test/explore an LTSP setup. These instruction are specific to using VirtualBox as the VM software, Ubuntu 18.04 Desktop as the OS, using the "2-NIC" setup. There are 2 common networking approaches to run LTSP in a classroom, this 2-NIC setup allows for the classroom clients to be isolated from the building's network (the WAN) yet still access its resources.

##  Overview
Directions are provided below this "Overview" section. Basically you will:
1. Install/Setup VirtualBox
1. Create the initial virtual machine (VM)
1. Install Ubuntu Desktop
1. Update VM settings
1. Convert basic Desktop to also be the LTSP server.
1. Create a Client VM
1. Test client

## Instructions
### 1. Setting up VirtualBox
1. Download and install the VirtualBox software as well as the helper-package: "VB guest addons".

### 2. Create (virtual) Teacher Computer
1.  "Virtual Computer"

### 3. Install Ubuntu on the Teacher Computer
1. Download & install Ubuntu Desktop, 18.04, 64 bit OS on this 'new computer' (i.e. virtual machine (VM), aka "teacher computer" or LTSP server).

### 4. Update the settings on this VM

### 5. Transform basic Ubuntu install --> LTSP server
1.  Boot, run a few commands & convert Teacher computer to work as an LTSP server.

### 6. Create a Client VM to boot from server
1. This new VM has no storage i.e. it has no hard drive and will serve as a sample client that will boot off of your LTSP server.

### 7. Test new LTSP setup
1. including internet ("WAN") access.