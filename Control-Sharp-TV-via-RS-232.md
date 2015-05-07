Download AquosServer and RFLib from http://www.ronfrazier.net/mythtv/0.24/index.html

`sudo mkdir /usr/local/scripts/aquosserver`  
`cd /usr/local/scripts/aquosserver`  
`sudo wget http://www.ronfrazier.net/mythtv/0.24/downloads/aquosserver.tar.gz`  
`sudo wget http://www.ronfrazier.net/mythtv/0.24/downloads/RFLibs_20110807.tar.gz`  
`sudo tar xvzf *.gz`

Edit aquosserver.pl to use correct interface, in my case ttyUSB0:

`sudo nano aquosserver.pl`  
Change `/dev/ttyS2` to `/dev/ttyUSB0`

Download perl serial port module:

`sudo apt-get install libdevice-serialport-perl`

Run the script with the following command:

`sudo ./aquosserver.pl`

Make sure Raspberry Pi is connected to TV's RS-232 port and open another ssh connection. Then run the following command:

`nc localhost 4684`

Now enter commands, refer to the link below for more information.

http://mythtvblog.blogspot.com/2009/05/controlling-sharp-aquos-tv-via-serial.html