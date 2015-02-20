### How to get AX88179 USB NIC working

The driver is included in the latest Raspbian distro (Linux kernel 3.18.7-v7+).

However there are still two steps required:

1. `sudo nano /etc/modules` then add `ax88179_178a`
2. `sudo nano /etc/network/interfaces` then add `iface eth1 inet dhcp`

Reboot and enjoy.