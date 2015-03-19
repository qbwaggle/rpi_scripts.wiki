### Introduction

I'm assuming you have Deluge installed on your system. If not, you can do so with the following command:  
`sudo apt-get install deluge-common deluged deluge-console deluge-web`

FYI - my instructions are heavily based on [this How To Geek tutorial](http://www.howtogeek.com/142044/how-to-turn-a-raspberry-pi-into-an-always-on-bittorrent-box/).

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
