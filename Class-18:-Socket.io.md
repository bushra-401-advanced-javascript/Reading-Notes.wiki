# Web Sockets

**Web Socket** is a communication protocol between the Client and the Server over a TCP connection.  
Web sockets are used for real-time data transfers because they remain open all the time, so when a client triggers a request to the server it doesn't close the connection after receiving the response.

# Socket.io

**Socket.io** is a JS library for real-time web apps that enables real-time communication between the client and the web server, using the Web Socket protocol, and it provides additional functionalities such as:
- broadcasting
- namespacing
- other means of segmenting connected clients into groups
Socket.io is generally divided into two parts:
- client-side --> the library that runs inside the browser
- server-side --> the library that runs for NodeJs

# Connections

### TCP vs Socket.io connections

  \- | TCP | Socket.io
---|-----|-----------
connection| TCP keep-alive connection directly to a server| HTTP connection and WebSocket Protocol to keep alive


# Messaging

Events are sent and received in Socket.io the same as with the standard node events:
- `emit()` --> send events
- `on()` --> receive events
- not every client will have a listener for every event
- the server may not have a listener for every event a client sends