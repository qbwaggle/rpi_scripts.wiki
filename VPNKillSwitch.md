### Instructions

Download my 'vpnkillswitch' script and install... this will change your Raspberry Pi firewall rules to only allow communication through the VPN connection. It will also attempt to re-connect the VPN if it is disconnected for whatever reason:  
`mkdir /usr/vpnkillswitch`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/vpnkillswitch/master/openvpn_pia/service.sh`  
`wget -P /usr/vpnkillswitch https://raw.githubusercontent.com/qbwaggle/vpnkillswitch/master/openvpn_pia/run.sh`  
`chmod 755 /usr/vpnkillswitch/*.sh`  
`cp /usr/vpnkillswitch/service.sh /etc/init.d/vpnkillswitch`  
`update-rc.d vpnkillswitch defaults`  

Now restart with `sudo reboot`.