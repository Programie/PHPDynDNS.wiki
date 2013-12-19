On this page I will show you some stuff you may realize using PHP DynDNS.

### Dynamic firewall using iptables

You should protect your server against bad guys on the net. One good thing is to only open the SSH port for specific IP addresses (For example your external IP address of your router).

So you may think a simple *iptables -A INPUT -p tcp --dport 22 -s yourhost.example.com -j ACCEPT* is enough. Yes, but that only works if the external IP address of your router does not change because iptables does not lookup the hostname every time it checks the rule.

The solution is to lookup the hostname on every change. And that is the point where PHP DynDNS is coming in.

PHP DynDNS can execute commands after the hostname has been updated successfully. And such a command might reload your iptables rules from a file which also forces iptables to re-lookup your dynamic hostname.

The post processing script might look like the following:

```sh
#! /bin/sh
/sbin/iptables-restore < /path/to/your/iptables.rules
```

The iptables.rules might look like the following:

```
*filter

# Set defaults
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]

# Allow already established connections
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
-A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
-A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow local connections
-A INPUT -i lo -j ACCEPT
-A OUTPUT -o lo -j ACCEPT
-A FORWARD -i lo -o lo -j ACCEPT

# Allow HTTP
-A INPUT -p tcp --dport 80 -j ACCEPT

# DynDNS
-A INPUT -p tcp --dport 22 -s yourhost.example.com -j ACCEPT

COMMIT
```

**Note:** You have to call the script with root permissions (e.g. sudo)! Simply allow the user running the webserver (e.g. www-data) to execute the script as root (e.g. add *www-data ALL=(ALL) NOPASSWD:/opt/scripts/update_dyndns_iptables.sh* to your /etc/sudoers file).