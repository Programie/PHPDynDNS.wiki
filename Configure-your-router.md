# Fritz!Box

* DynDNS Provider: `Custom`
* Update URL: `https://your.domain/path/to/phpdyndns?username=<username>&password=<pass>&hostname=<domain>&ipaddress=<ipaddr>`
* Domain: `your.configured.host.of.your.domain`
* Username: `your configured username`
* Password: `your configured password`

# Cronjob (crontab)

Use this variant only if your router does not support sending updates to (custom) DynDNS services as every request will cause an update to your DNS zone!

```
* * * * * curl https://your.domain/path/to/phpdyndns?username=your-username&password=your-password&hostname=your.domain.tld
```
This will update your domain `your.domain.tld` every minute.

Replace `your-username`, `your-password` and `your.domain.tld` with your configured username, password and domain.