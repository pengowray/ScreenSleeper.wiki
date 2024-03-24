## Editing config

Default configuration file
```json
{
  "ConfigVersion": "1.0",
  "Server": "mqtt.example.com",
  "Protocol": "mqtt",
  "Port": "auto-ha",
  "SocketPath": "/",
  "Username": "screensleeper",
  "Password": "yourpassword",
  "AutoConnect": true,
  "AllowBadSSL": false,
  "Triggers": [
    {
      "Topic": "my_pc/sleep/set",
      "Payload": "on",
      "Action": "Lock;ScreenOff"
    }
  ]
}
```

### ConfigVersion
```json
  "ConfigVersion": "1.0",
```
No other valid values. To allow easier forward compatibility.

### Server
```json
  "Server": "mqtt.example.com",
```
MQTT server address.

If the server ends with "example.com", no attempt will be made to autoconnect.

If you have a complete uri to connect to, such as `wss://server.example.com:443/example-mqtt/`, you may have to break it into parts. This example is broken up into `Protocol`://`Server`:`Port`/`SocketPath`, so the start of the config file becomes:

```json
{
  "ConfigVersion": "1.0",
  "Server": "server.example.com",
  "Protocol": "wss",
  "Port": "443",
  "SocketPath": "/example-mqtt/",
```

### Protocol
```json
  "Protocol": "mqtt",
```
Valid protocol options are: `mqtt`, `mqtts`, `ws`, `wss`

ws and wss use a WebSocket connection. 

`mqtts` and `wss` use TLS/SSL. It should not connect to a non-secure connection when one of these options is chosen, but I have not verified this to be true. See also: `AllowBadSSL`

See also:
* if `AllowBadSSL` is true, TLS/SSL connections will still be allowed for invalid or self-signed certificates.
* `Port` may change depending on protocol chosen (if it's set to an `auto` option)
*  use `SocketPath` to specify the uri path for WebSocket connections (`ws` and `wss`).

### Port

```json
  "Port": "auto-ha",
```
### SocketPath

```json
  "SocketPath": "/",
```
For WebSocket connections (ws and wss), this is where the mqtt websocket socket is located. e.g. if the server is at "wss://example.com/server/mqtt/", then SocketPath is "/server/mqtt/"

Note: the initial `/` is optional and is ignored. 

Only used for WebSocket connections. Setting is ignored for `mqtt` and `mqtts` connections.

See also:
 * `Protocol` 
 * `Topic` also looks like a path but is different.

