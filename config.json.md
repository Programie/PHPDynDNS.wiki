The config.json file (Stored in the data directory) is the main configuration file of PHP DynDNS.

All configuration stuff (Including user provider configuration) is done in this file.

The file has the following structure:

```json
{
  "userProvider" : "xml",
  "userProviderConfig" :
  {
    "xml" :
    {
      "filename" : "data/users.xml"
    }
  }
}
```