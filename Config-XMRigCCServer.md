## Remote deploy of XMRigDaemon(miner) configs

* The miner specific config files have to be stored within the defined folder (defined in config_cc.json), or if not specified, the root folder of the xmrigCCServer.

* The specific config filename has to be in the format "hostname_config.json" or if you defined an alternative worker-id "myworkername_config.json". 

* If you dont provide a client specific config, the default_miner_config.json is transfered to the miner, if you trigger the "update" action via the Dashboard or the REST service. 

* The client will be automatically restarted, when the config is applied.

## XMRigCCServer config
```
{
    "background": false,                            // true to run the cc-server in the background (no console)
    "colors": true,                                 // false to disable colored output
    "log-file": null,                               // log all output to a file
    "syslog": false,                                // use system log for output messages
    "cc-server": {
        "port": 3344,                               // port the CC Server will listens on
        "use-tls" : false,                          // use tls for CC communication (needs to be enabled on miners too)
        "cert-file" : "server.pem",                 // when tls is turned on, use this to point to the right cert file
        "key-file" : "server.key",                  // when tls is turned on, use this to point to the right key file
        "access-token": "mySecret",                 // access token for CC Clients (should be set!!!)
        "user": "admin",                            // admin user for access CC Dashboard
        "pass": "pass",                             // admin pass for access CC Dashboard
        "client-config-folder" : null,              // folder which contains the client-config files (null=current)
        "custom-dashboard" : "index.html"           // dashboard html file
    }
}
```