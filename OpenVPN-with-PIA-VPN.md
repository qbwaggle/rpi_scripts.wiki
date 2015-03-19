### Introduction

This script will do the following:

* Install OpenVPN package (and required dependencies)
* Download Private Internet Access (PIA) server config files
* Configure OpenVPN with the PIA server of your choosing, and automatically connect on system start
* Change DNS servers to PIA instead of ISP/router default to prevent DNS leaks
* Install custom vpnkillswitch service that will:
** Provide kill switch protection (i.e., apply IPTables rules to restrict internet when VPN is disconnected)
** Detect when VPN goes does and attempt to reconnect

### Instructions

Running the script is easy.  

Download `install.sh` then run the following commands:  

`sudo chmod 755 install.sh`  
`sudo ./install.sh`  

While the script is running you will be asked which PIA VPN server you'd like to connect to (e.g., Netherlands) and you will be prompted for your PIA credentials.

### Uninstall

Download `uninstall.sh` and run `sudo chmod 755 uninstall.h` then `sudo ./uninstall.h`.

### Do It Yourself (without the script)

The following instructions accomplish the same thing as the script.  
(Please note that the contents of this Wiki could be out of date relative to the script.)

First make sure everything is up-to-date:  
`sudo apt-get update`  
`sudo apt-get upgrade`  
`sudo apt-get dist-upgrade`  

Next install OpenVPN:  
`sudo apt-get install openvpn`  

Download PIA config files:  
`mkdir /etc/openvpn/pia`  
`wget -P /etc/openvpn/pia https://www.privateinternetaccess.com/openvpn/openvpn.zip`  
`unzip /etc/openvpn/pia/openvpn.zip -d /etc/openvpn/pia`  
NOTE: If unzip is not installed then first run `sudo apt-get install unzip`  

Decide which PIA server you wish to connect to. In the steps below I'm going to assume the 'Netherlands' server, but please substitute with the server of your choice.

To see server choices:  
`cd /etc/openvpn/pia`  
`ls *.ovpn`  

Pick your server, in my case 'Netherlands':  
`cp /etc/openvpn/pia/Netherlands.ovpn /etc/openvpn/Netherlands.conf`  
`cp /etc/openvpn/pia/*.crt /etc/openvpn`  
`cp /etc/openvpn/pia/*.pem /etc/openvpn`

Next create a file called 'login.info' which will contain your PIA login and password. Substitute [login] and [password] (don't include brackets) below with your login credentials:  
`cd /etc/openvpn`  
`echo [login] >> login.info`  
`echo [password] >> login.info`  
`chmod 400 login.info`  
`sed -i 's/auth-user-pass/auth-user-pass login.info/g' "Netherlands.conf"`  

Now we tell OpenVPN to automatically connect at boot:  
`echo "AUTOSTART=\"Netherlands\"" >> /etc/default/openvpn`  

These next commands will manually change your Raspberry Pi to use PIA DNS servers (to help prevent your ISP DNS leaking your ISP IP address):  
`cp /etc/dhcp/dhclient.conf /etc/dhcp/dhclient.old`  
`echo "supersede domain-name-servers 209.222.18.222, 209.222.18.218;" >> /etc/dhcp/dhclient.conf`  
`echo "supersede domain-search \"127.0.0.1\";" >> /etc/dhcp/dhclient.conf`  
`echo "supersede domain-name \"127.0.0.1\";" >> /etc/dhcp/dhclient.conf`  
NOTE: The preceding instructions for DNS servers assume you do not have resolvconf installed on your system. If you do, the required steps could be different.

Download my 'vpnkillswitch' script and install... this will change your Raspberry Pi firewall rules to only allow communication through the VPN connection. It will also attempt to re-connect the VPN if it is disconnected for whatever reason:  
`mkdir /usr/vpnkillswitch`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/rpi_scripts/master/openvpn_pia/service.sh`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/rpi_scripts/master/openvpn_pia/run.sh`  
`chmod 755 /usr/vpnkillswitch/*.sh`  
`cp /usr/vpnkillswitch/service.sh /etc/init.d/vpnkillswitch`  
`update-rc.d vpnkillswitch defaults`  

Now restart with `sudo reboot`.