Download the netinst ISO (in my case Debian 8.2.0)

Create a new VM.

`apt-get update`  
`apt-get upgrade`  
`apt-get install make gcc fuse linux-headers-3.16.0-4-amd64`  

Under "Virtual Machine" in the menu bar, choose "Install VMware Tools".

`mkdir /mnt/cdrom`  
`mkdir ~/tmp`  
`mount /dev/cdrom /mnt/cdrom`  
`cd ~/tmp`  
`tar zxf /mnt/cdrom/VMwareTools-10.0.0-<xxxx>.tar.gz`  
`umount /dev/cdrom`  
`cd vmware-tools-distrib`  
`./vmware-install.pl`  

Hit ENTER several times at the prompts to complete the install.

After sharing a folder in the settings, it appears on the guest OS at /mnt/hgfs/