A web socket is defined as a two-way communication between the servers and the clients, which mean both the parties communicate and exchange data at the same time. The Websocket protocol is specified in the [RFC6455](https://tools.ietf.org/html/rfc6455) and the corresponding client-side [Websocket API](https://www.w3.org/TR/websockets/) is defined by the W3C.
For more information about web sockets see the following tutorials
* [Mozilla - web sockets tutorial](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications)
* [Tutorialspoint - web sockets tutorial](https://www.tutorialspoint.com/websockets/websockets_overview.htm)

The AsTeRICS Runtime Environment (ARE) provides a websocket at ```ws://localhost:8082/ws/astericsData``` which can be used to send data from a running AsTeRICS model to a web client or vice versa. 

# Web socket demo
Please try this [web socket demo](http://asterics.github.io/AsTeRICS/webapps/startpage/index.html#submenuSolutionDemos:asterics-networkio-websocket) to see how it works. You can also clone and edit the corresponding [git repository](https://github.com/asterics/asterics-networkio-websocket).

# Web socket echo example - step by step
Sends a text message to the ARE model and echoes the sent message back to the web client.

## Prerequisites
* [AsTeRICS 3.0 installed and ARE running](https://github.com/asterics/AsTeRICS/releases/tag/v3.0)
* [WebSocket plugin](http://asterics.github.io/AsTeRICS/webapps/WebACS/help/index.html?plugins&processors/WebSocket.htm)

### Create model with WebSocket plugin

1. Open the [WebACS](http://asterics.github.io/AsTeRICS/webapps/WebACS/?areBaseURI=http://localhost:8081)
2. Add a WebSocket plugin (Components tab, Processors/Web/WebSocket)
3. Connect the output port ```OutA``` to its input port ```InA```

![Websocket plugin with output port OutA connected to input port InA](https://github.com/asterics/AsTeRICS/raw/master/Documentation/Doc-Images/Websocket/Websocket-echo-connection.JPG) 

