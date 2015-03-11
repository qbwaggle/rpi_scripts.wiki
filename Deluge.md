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
`sudo apt-get build-dep libtorrent-rasterbar`

`sudo reboot`

`wget http://downloads.sourceforge.net/project/libtorrent/libtorrent/libtorrent-rasterbar-1.0.3.tar.gz`  
`tar xvzf libtorrent-rasterbar-1.0.3.tar.gz`  
`cd libtorrent-rasterbar-1.0.3`  
`./configure --enable-python-binding`   
`cd bindings/python/`  
`python setup.py build`  
`sudo python setup.py install`  
`cd ../..`  
`make`  
`sudo checkinstall`

`sudo reboot`

Check that libtorrent installed:  
`python -c "import libtorrent as lt; print lt.version"`

### Install Deluge

The version of Deluge that comes packaged with Raspbian has some issues, so I prefer the following method:

`sudo nano /etc/apt/sources.list`  
Add the following:
`deb http://ppa.launchpad.net/deluge-team/ppa/ubuntu precise main`  

`sudo apt-get update`
`sudo apt-get install -t precise deluge-common deluged deluge-web deluge-console`