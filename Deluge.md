### Compile & Install: libtorrent 1.0.3

As of this writing, Deluge is bundled with libtorrent 0.15.10 which has some issues that cause Deluge to crash and/or behave oddly. Therefore, it's best to compile and install libtorrent 1.0.3 from source.

Modify sources.list:  
`sudo nano /etc/apt/sources.list`  
Uncomment this line and save then exit:  
`deb-src http://mirror.ox.ac.uk/sites/archive.ra ... /raspbian/ wheezy main contrib non-free rpi`

`sudo apt-get update`  
`sudo apt-get upgrade`  
`sudo apt-get dist-upgrade`

`sudo reboot`

Install dependencies:  
`sudo apt-get install scons build-essential libboost-filesystem-dev libboost-program-options-dev libboost-system-dev libboost-thread-dev libboost-all-dev checkinstall`

`sudo reboot`

`wget http://downloads.sourceforge.net/project/libtorrent/libtorrent/libtorrent-rasterbar-1.0.3.tar.gz`  
`tar xvzf libtorrent-rasterbar-1.0.3.tar.gz`  
`cd libtorrent-rasterbar-1.0.3`  
`./configure --enable-python-binding`  
NOTE: If the previous step isn't completing without error, try the following command then re-run: `cp /usr/lib/libboost-python-p27.so.1.49.0 /usr/lib/libboost-python.so`  
`make`  
`sudo checkinstall`

`sudo reboot`

Check that libtorrent installed:  
`python -c "import libtorrent as lt; print lt.version"`

### Install Deluge

`sudo apt-get install deluged`  
`sudo apt-get install deluge-console`  
`sudo apt-get install deluge-web`

Start the daemon then close it - this will create the config file:  
`deluged`  
`sudo pkill deluged`