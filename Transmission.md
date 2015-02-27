### Installation

`sudo apt-get install transmission-daemon`  
`sudo apt-get install transmission-remote-cli`  

Edit config file: `/etc/transmission-daemon/settings.json` [[Documentation](https://trac.transmissionbt.com/wiki/EditConfigFiles)]

If you edit the folder locations (downloads, incomplete, watch) make sure to properly set the permissions.  
For example:  
`sudo chown -R debian-transmission:debian-transmission ~/complete`  
`sudo chmod -R 755 ~/complete`

### Accessing from PC/Mac

Transmission Remote GUI [[Link](https://code.google.com/p/transmisson-remote-gui/)]