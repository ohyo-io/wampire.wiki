To get started using wampire as a stand-alone service, without writing any code, follow these steps:

1. [Install](https://github.com/ohyo-io/wampire/wiki/Getting-Started#installation) the wampire package.
2. [Build](https://github.com/ohyo-io/wampire/wiki/Getting-Started#build-the-router) `wampire`, the wampire router service.
3. [Configure](https://github.com/ohyo-io/wampire/wiki/Getting-Started#configure-the-router) `wampire` by editing the configuration file, if needed.
4. [Run](https://github.com/ohyo-io/wampire/wiki/Getting-Started#run-the-router) the `wampire` router service.

## Install the wampire package
```bash
git clone https://github.com/ohyo-io/wampire.git
```

## Build the Router
```bash
cd wampire && cargo build
```

## Configure the Router

Edit the file `wampire/etc/wampire.json` to configure the router.  This is a JSON file that specifies settings for a router and for the realms within that router.  The default config file looks like this:
```json
{
    "websocket": {
        "address": ":8080",
        "cert_file": "",
        "key_file": ""
    },
    "rawsocket": {
        "tcp_address": "",
        "tcp_keepalive_interval": "180s",
        "unix_address": "",
        "max_msg_len": 0
    },
    "log_path": "",
    "router": {
        "realms": [
            {
                "uri": "wampire.reaml1",
                "strict_uri": false,
                "allow_disclose": true,
                "allow_anonymous": true
            }
        ],
        "debug": false
    }
}
```

If `log_path` is not specified or is "", then wampire will log to stdout.

Automatic creation of realms is enabled by specifying a `realm_template` in the config file.  This means that when a client joins a realm, that the realm is automatically created within the router if it does not already exist.  Here is an example realm template config:
```json
{
    ...
    "router": {
        "realm_template": {
            "anonymous_auth": true,
            "allow_disclose": true
        },          
    }
}
```

## Run the Router
Binaries located in `target/debug` or `target/release` folder.
```bash
./wampire
```

If the config file is not in `./etc/wampire.json`, then use the `-c` flag and give a path to the config file:
```
./wampire -c /path/to/conf/wampire.conf
````

## Configuration Details

The configuration file is loaded into the following structure:
```go
type Config struct {
    // Websocket configuration parameters.                                      
    WebSocket struct {
        // String form of address (example, "192.0.2.1:25", "[2001:db8::1]:80")
        Address string `json:"address"`
        // Files containing a certificate and matching private key.             
        CertFile string `json:"cert_file"`
        KeyFile  string `json:"key_file"`
    }

    // RawSocket configuration parameters.                                      
    RawSocket struct {
        // String form of address (example, "192.0.2.1:25", "[2001:db8::1]:80")
        TCPAddress string `json:"tcp_address"`
        // TCP keepalive interval.  Set to 0 to disable.                        
        TCPKeepAliveInterval time.Duration `json:"tcp_keepalive_interval"`
        // Path to Unix domain socket.                                          
        UnixAddress string `json:"unix_address"`
        // Maximum message length server can receive. Default = 16M.            
        MaxMsgLen int `json:"max_msg_len"`
    }

    // File to write log data to.  If not specified, log to stdout.             
    LogPath string `json:"log_path"`
    // Router configuration parameters.                                         
    // See https://docs.rs/wampire/0.1.1/wampire/#RouterConfig            
    Router wampire.RouterConfig
}
```

Note: All boolean values default to `false` if not specified.

Within the `"router"` section of the config, the value `"realms"` is a list of realms to be configured on the router.  
Each realm in the list has the form:

```json
{
    "uri": string,
    "strict_uri": boolean,
    "allow_disclose": boolean,
    "anonymous_auth": boolean
}
```