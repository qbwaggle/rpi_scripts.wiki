### Installation

`sudo apt-get install transmission-daemon`  
`sudo apt-get install transmission-remote-cli`  

Edit config file: `/etc/transmission-daemon/settings.json` [[Documentation](https://trac.transmissionbt.com/wiki/EditConfigFiles)]

If you edit the folders (downloads, incomplete, watch) make sure to properly set the permissions:  
`sudo chown -R debian-transmission:debian-transmission ~/complete` (for example)  
`sudo chmod -R 755 ~/complete`