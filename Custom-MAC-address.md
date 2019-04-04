# Spoofing the eth0 MAC address

Edit the file `/boot/cmdline.txt`

Add the following code to the end of the existing line

`smsc95xx.macaddr=xx:xx:xx:xx:xx:xx` where the xx-part should be the MAC address that you want to spoof.

Reboot and profit.