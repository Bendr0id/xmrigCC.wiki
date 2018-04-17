# XMRigCCServer

### Option 1 - Generate TLS certificates

```
openssl genrsa -out server.key 1024
openssl req -days 365 -out server.pem -new -x509 -key server.key
```

### Option 2 - Use letsencrypt / certbot

Follow the guide:
https://certbot.eff.org/

After settings up make sure you copy your cert and keyfile to your XMRigCCServer folder whenever they change.

```
sudo cp /etc/letsencrypt/live/yourdomain.com/privkey.pem /path/to/xmrigCC/server.key
sudo cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem /path/to/xmrigCC/server.pem
```

## Configuration of XMRigCCServer

Make sure you enable tls in your XMRigCCServer config: (config_cc.json)

```
 "cc-server": {
...
        "use-tls" : true,
        "cert-file" : "server.pem",
        "key-file" : "server.key",
...
    }
```