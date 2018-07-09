# API Reference
[![GoDoc](https://godoc.org/github.com/ohyo-io/wampire?status.svg)](https://godoc.org/github.com/ohyo-io/wampire/transport)

Any combination of clients, using different transports and serializations, can all communicate with each other 
through the same wampire router.

# Transport Options

* [Websocket](https://en.wikipedia.org/wiki/WebSocket)
* [RawSocket](http://wamp-proto.org/static/rfc/draft-oberstet-hybi-crossbar-wamp.html#rawsocket)
* [Local (in-process)](https://github.com/ohyo-io/wampire/wiki/Transports#local-transport)

#### Serializations
For all transports except the local transport, [JSON](https://en.wikipedia.org/wiki/JSON), 
[MessagePack](http://msgpack.org/index.html), and [CBOR](https://tools.ietf.org/html/rfc7049) serialization is available.

#### Transport Layer Security (TLS)
For all transports except the local transport, [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) is available.

## Websocket Transport

Wampire uses the [Gorilla WebSocket](https://github.com/gorilla/websocket) package as its websocket implementation.

## RawSocket Transport

The RawSocket transport works over TCP and Unix sockets.  When configuring RawSocket clients or servers, 
a maximum receive size limit may be specified by either.  This limits the maximum message size that a 
client or server is willing to receive.  If not specified, the size limit is 16Mb.

## Local Transport

The local transport, is a direct in-process connection between a client and the router. This is used to connect 
clients to the router when the clients are embedded in the same application as the router. Doing this eliminates 
the need for any socket and serialization overhead, and does not require authentication.