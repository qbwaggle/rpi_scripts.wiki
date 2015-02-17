### Introduction

This script will do the following:

* Install OpenVPN package (and required dependencies)
* Download Private Internet Access (PIA) server config files
* Configure OpenVPN with PIA and the server of your choosing
* Apply IPTables rules to function as a kill switch in case VPN is disconnected
* Change DNS servers to PIA instead of ISP/router default to prevent DNS leaks
* Install script to reconnect VPN if disconnected
* Configure OpenVPN client to automatically connect to PIA VPN on system start

### Instructions

Running the script is easy. Download `openvpn_pia_setup.sh` then run the following commands:  
`sudo chmod 755 openvpn_pia_setup.sh`  
`sudo ./openvpn_pia_setup.sh`