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
