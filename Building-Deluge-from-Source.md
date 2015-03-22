### Introduction

As of this writing, Deluge is bundled with libtorrent 0.15.10 which has some issues that cause Deluge to crash and/or behave oddly. Therefore, this wiki will show you how to install Deluge 1.3.11 and libtorrent 1.0.3 from source. However, on my Raspberry Pi 2 Model B, even after compiling from source I still have some issues. It works, but still seems to crash more frequently than I'd like (and I get some errors in the log that I can't quite pin down). But it seems users with Raspberry Pi 1 have more success.

You can follow the instructions below to build from source, or if you are running a Raspberry Pi 2 Model B you can just download the deb packages I posted and install with `sudo dpkg -i <name of package>.deb` (sorry - I still need to upload my deb package)

### Dependencies

Let's make sure all the tools needed to build Deluge and libtorrent are installed.  
First, we need to edit the sources.list file to enable the apt-get build-dep command:  
`sudo nano /etc/apt/sources.list`  
Uncomment the following line then press CTRL+x to save and exit:  
`deb-src http://mirror.ox.ac.uk/sites/archive.ra ... /raspbian/ wheezy main contrib non-free rpi`

Now run the following commands:  
`sudo apt-get update`  
`sudo apt-get upgrade`  
`sudo apt-get dist-upgrade`

Now let's get the dependencies:  
`sudo apt-get build-dep libtorrent-rasterbar`  
`sudo apt-get build-dep deluge`  
`sudo apt-get install check install`  
`sudo apt-get install python python-twisted python-openssl python-setuptools intltool python-xdg python-chardet geoip-database python-libtorrent python-notify python-pygame python-glade2 librsvg2-common xdg-utils python-mako`

### libtorrent 1.0.3

Download the source code and unpack:  
`mkdir ~/src`  
`cd ~/src`  
`wget http://downloads.sourceforge.net/project/libtorrent/libtorrent/libtorrent-rasterbar-1.0.3.tar.gz`  
`tar xvzf libtorrent-rasterbar-1.0.3.tar.gz`

Now time to build:  
`cd libtorrent-rasterbar-1.0.3`  
`./configure --enable-python-binding`   
`make` (This will take some time... possibly a few hours)  
`sudo checkinstall`  
`sudo ldconfig`

Check that libtorrent installed:  
`python -c "import libtorrent as lt; print lt.version"`  
It should output 1.0.3.

### Deluge 1.3.11

Coming soon