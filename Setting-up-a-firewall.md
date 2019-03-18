# Setting up a firewall
A simple and straightforward firewall solution is `ufw`. (Uncomplicated Fire Wall)

`sudo apt install ufw`

### Enable it

`sudo ufw enable`

### Disable it

`sudo ufw disable`

### To open a port

`sudo ufw allow 22`

### To close a port

`sudo ufw deny 22`

### Protocol specific

`sudo ufw allow 22/tcp`

### Show status

`sudo ifw status`

### Limit attempts
Limit login attempts on ssh port using tcp: this denies connection if an IP address has attempted to connect six or more times in the last 30 seconds

`sudo ufw limit ssh/tcp`