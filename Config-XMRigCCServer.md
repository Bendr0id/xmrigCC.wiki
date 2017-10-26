## XMRigCCServer Config
```
{
    "background": false,                            // true to run the cc-server in the background (no console)
    "colors": true,                                 // false to disable colored output
    "log-file": null,                               // log all output to a file
    "syslog": false,                                // use system log for output messages
    "cc-server": {
        "port": 3344,                               // port the CC Server will listens on
        "access-token": "mySecret",                 // access token for CC Clients (should be set!!!)
        "user": "admin",                            // admin user for access CC Dashboard
        "pass": "pass",                             // admin pass for access CC Dashboard
        "client-config-folder" : null,              // folder which contains the client-config files (null=current)
        "custom-dashboard" : "index.html"           // dashboard html file
    }
}
```

## Client configs to publish

* The miner specific config files have to be stored within the defined folder (defined in config_cc.json), or if not specified, the root folder of the xmrigCCServer.

* The Client specific config filename has to be in the format "hostname_config.json" or if you defined an alternative worker-id "myworkername_config.json". 

* If you dont provide a client specific config, the default_config.json is transfered to the client, if you trigger the "update" action. 

* The client will be automatically restarted, when the config is applied.