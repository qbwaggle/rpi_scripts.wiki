### 1. Virtual Machine

a. Install VMware Fusion and use the Debian netinst ISO to create the VM:  
[https://www.debian.org/CD/netinst/](https://www.debian.org/CD/netinst/)

b. The default settings should work (for me: 512MB RAM, 1 CPU core, etc) except I changed the Network settings to "Bridged Networking - Autodetect".

c. During the install, do not choose a desktop environment (everything will be done using the command line).

### 2. VMware Tools

a. Run the following commands to install dependencies for VMware Tools.

`apt-get update`  
`apt-get upgrade`  
`apt-get install make gcc fuse linux-headers-3.16.0-4-amd64`  

b. Under "Virtual Machine" in the menu bar, choose "Install VMware Tools".

`mkdir /mnt/cdrom`  
`mkdir ~/tmp`  
`mount /dev/cdrom /mnt/cdrom`  
`cd ~/tmp`  
`tar zxf /mnt/cdrom/VMwareTools-10.0.0-<xxxx>.tar.gz`  
`umount /dev/cdrom`  
`cd vmware-tools-distrib`  
`./vmware-install.pl`  

Hit ENTER several times at the prompts to complete the install.

c. After sharing a folder in the settings, it appears on the guest OS at /mnt/hgfs/

### 3. OpenVPN



### 4. Deluge

### 5. VPN Kill Switch