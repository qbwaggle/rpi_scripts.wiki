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

a. Install OpenVPN and unzip:

`sudo apt-get install openvpn unzip`  

b. Download PIA config files:

`mkdir /etc/openvpn/pia`  
`wget -P /etc/openvpn/pia https://www.privateinternetaccess.com/openvpn/openvpn.zip`  
`unzip /etc/openvpn/pia/openvpn.zip -d /etc/openvpn/pia` 

c. Decide which PIA server you wish to connect to. In the steps below I'm going to assume the 'Netherlands' server, but please substitute with the server of your choice.

To see server choices:  
`cd /etc/openvpn/pia`  
`ls *.ovpn`

Pick your server, in my case 'Netherlands':  
`cp /etc/openvpn/pia/Netherlands.ovpn /etc/openvpn/Netherlands.conf`  
`cp /etc/openvpn/pia/*.crt /etc/openvpn`  
`cp /etc/openvpn/pia/*.pem /etc/openvpn`

d. Next create a file called 'login.info' which will contain your PIA login and password. Substitute **login** and **password** below with your login credentials:

`cd /etc/openvpn`  
`echo [login] >> login.info`  
`echo [password] >> login.info`  
`chmod 400 login.info`  
`sed -i 's/auth-user-pass/auth-user-pass login.info/g' "Netherlands.conf"`  

Now we tell OpenVPN to automatically connect at boot:  
`echo "AUTOSTART=\"Netherlands\"" >> /etc/default/openvpn`  

e. These next commands will manually change your Raspberry Pi to use PIA DNS servers (to help prevent your ISP DNS leaking your ISP IP address):

`cp /etc/dhcp/dhclient.conf /etc/dhcp/dhclient.old`  
`echo "supersede domain-name-servers 209.222.18.222, 209.222.18.218;" >> /etc/dhcp/dhclient.conf`  
`echo "supersede domain-search \"127.0.0.1\";" >> /etc/dhcp/dhclient.conf`  
`echo "supersede domain-name \"127.0.0.1\";" >> /etc/dhcp/dhclient.conf`  
NOTE: The preceding instructions for DNS servers assume you do not have resolvconf installed on your system. If you do, the required steps could be different.

f. Reboot with `reboot`

### 4. Deluge

a. Install deluge:
  
`apt-get install deluge-common deluged deluge-console deluge-web`

b. Run deluged once and then stop it, just to make sure the config files are created:

`duluged`  
`pkill deluged`

c. Now edit the auth file and enter your username ("pi" by default on Raspberry Pi) and choose a password (it can be anything):

`sudo nano ~/.config/deluge/auth`

Add the following, replacing <user> and <password> as instructed above:  
`<user>:<password>:10`  
For example: `pi:mysecretpassword:10`  
Save and exit nano.

d. Back at the command prompt, enter the following commands to launch deluged and deluge-console:

`deluged`  
`deluge-console`

Now type the following three commands:  
`config -s allow_remote True`  
`config allow_remote`  
`exit`

Now restart deluged again:  
`pkill deluged`  
`deluged`

e. You can now launch Deluge from another machine (first change to Thin Client mode by unselecting "Classic Mode" under Preferences-Interface). Then use the Connection Manager to connect the daemon. You can now also modify your deluged settings, such as download folders and bandwidth preferences.
 
`sudo reboot`

### 5. VPN Kill Switch

Download my 'vpnkillswitch' script and install... this will change your Raspberry Pi firewall rules to only allow communication through the VPN connection. It will also attempt to re-connect the VPN if it is disconnected for whatever reason:  
`mkdir /usr/vpnkillswitch`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/vpnkillswitch/master/service.sh`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/vpnkillswitch/master/run.sh`  
`chmod 755 /usr/vpnkillswitch/*.sh`  
`cp /usr/vpnkillswitch/service.sh /etc/init.d/vpnkillswitch`  
`update-rc.d vpnkillswitch defaults`  

Now restart with `sudo reboot`.