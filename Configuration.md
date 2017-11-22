The configuration is done using JSON stored in the `config.json` file which looks like the following:

```json
{
    "server": "localhost",
    "ttl": 60,
    "users": {
        "myuser": {
            "password_hash": "$5$1IekWfmq$yVTjQcWsX/qK.TIws0NWAj0mmlyDFsSMw6nSFYHcyH8",
            "hosts": {
                "myhost.example.com": {
                    "zone": "example.com"
                },
                "anotherhost.example.com": {
                    "zone": "anotherhost.example.com"
                }
            },
            "post_process": "nohup sudo /opt/some-script.sh %hostname% %ipaddress% %entrytype%"
        }
    }
}
```

## Properties

* **server**: The DNS server to connect to (default: `localhost`)
* **ttl**: The TTL (time to live) for all DNS entries managed by PHPDynDNS (default: `60`)
* **users**: A map listing all users (the key of each entry is the username)
   * **password_hash**: The hashed password of the user (e.g. created with `mkpasswd -m sha-256`)
   * **hosts**: A map listing all hosts this user is able to update (the key of each entry is the hostname to update)
      * **zone**: The zone which contains this hostname
   * **post_process**: A command which should be executed after successfully updating the DNS entry (can contain placeholders, see note below)

## Placeholders for post_process option

There are a few placeholders which can be used in the `post_process` option to be replaced on execution.

* **%username%**: The username
* **%hostname%**: The hostname
* **%ipaddress%**: The new IP address
* **%entrytype%**: The DNS entry type (`A` for IPv4 or `AAAA` for IPv6)