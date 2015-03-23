### Introduction

I'm assuming you have Deluge installed on your system. If not, you can do so with the following command:  
`sudo apt-get install deluge-common deluged deluge-console deluge-web`

FYI - my instructions are heavily based on [this How To Geek tutorial](http://www.howtogeek.com/142044/how-to-turn-a-raspberry-pi-into-an-always-on-bittorrent-box/). If my instructions are moving too quickly, try this link for more details.

Run deluged once and then stop it, just to make sure the config files are created:  
`duluged`  
`sudo pkill deluged`

Now edit the auth file and enter your username ("pi" by default on Raspberry Pi) and choose a password (it can be anything):  
`sudo nano ~/.config/deluge/auth`  
Add the following, replacing <user> and <password> as instructed above:  
`<user>:<password>:10`  
For example: `pi:mysecretpassword:10`  
Save and exit nano.

Back at the command prompt, enter the following commands to launch deluged and deluge-console:  
`deluged`  
`deluge-console`  
Now type the following three commands:  
`config -s allow_remote True`  
`config allow_remote`  
`exit`  
Now restart deluged again:  
`sudo pkill deluged`  
`deluged`

### The Daemon

You can now launch Deluge from another machine (first change to Thin Client mode by unselecting "Classic Mode" under Preferences-Interface). Then use the Connection Manager to connect the daemon. You can now also modify your deluged settings, such as download folders and bandwidth preferences. If you're able to connect to your daemon, let's move on and make Deluge automatically launch at startup.

`sudo wget -O /etc/default/deluge-daemon http://cdn3.howtogeek.com/wp-content/uploads/gg/up/sshot5151a8c86fb85.txt`  
`sudo nano /etc/default/deluge-daemon`  
Change `DELUGED_USER="pi" # !!!CHANGE THIS!!!!` to the username you previously used in the auth file.
`sudo chmod 755 /etc/default/deluge-daemon`

`sudo wget -O /etc/init.d/deluge-daemon http://cdn3.howtogeek.com/wp-content/uploads/gg/up/sshot5151aa042ad11.txt`  
`sudo chmod 755 /etc/init.d/deluge-daemon`  
`sudo update-rc.d deluge-daemon defaults`  
NOTE: If you built Deluge from source, the binaries were likely installed to /usr/local/bin - and therefore we need to update the deluge-daemon file:  
`nano /etc/init.d/deluge-daemon` and change DAEMON1 to `/usr/local/bin/deluged` and DAEMON2 to `usr/local/bin/deluge-web`

That's it. Time to reboot.  
`sudo reboot`