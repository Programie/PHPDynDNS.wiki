PHP DynDNS can trigger user defined commands after the DynDNS hostname has been updated successfully.

A command might be "/opt/reload-iptables.sh" which automatically reloads iptables using the new IP-Address of the DynDNS hostname. You may want to take a look onto the [example usages page](Example-Usages) to see more examples.

See the documentation of the user provider to see how to define post processing commands.