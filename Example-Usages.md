On this page I will show you some stuff you may realize using PHP DynDNS.

# Dynamic firewall using iptables

You should protect your server against bad guys on the net. One good thing is to only open the SSH port for specific IP addresses (For example your external IP address of your router).

So you may think a simple **iptables -A INPUT -p tcp --dport 22 -s yourhost.example.com -j ACCEPT** is enough. Yes, but only till your router reconnects to the internet and gets a new IP address.

The problem: iptables does not lookup the hostname every time it checks the rule. So the solution is to lookup the hostname on every change.

And that is the point where PHP DynDNS is coming in. PHP DynDNS can execute commands after the hostname has been updated successfully. And such a command might reload your iptables rules from a file which also forces iptables to re-lookup your dynamic hostname.

The post processing script might look like the following:

```sh
#! /bin/sh
/sbin/iptables-restore < /path/to.your/iptables.rules
```

**Note:** You have to call that script with root permissions (e.g. sudo)! Simply allow the user running the webserver (e.g. www-data) to execute the script as root (e.g. add *www-data ALL=(ALL) NOPASSWD:/opt/scripts/update_dyndns_iptables.sh* to your /etc/sudoers file).