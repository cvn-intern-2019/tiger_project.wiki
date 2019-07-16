# Research Socket.IO Library

### 1. What Socket.IO is:
Socket.IO is a library that enables real-time, bidirectional and event-based communication between the browser and the server. It consists of:
* a Node.js server
* a Javascript client library for the browser (which can be also run from Node.js)

### 2. Main features:
* Reliability
* Auto-reconnection support
* Disconnection detection
* Binary support
* Multiplexing support
* Room support

### 3. Install:
`npm install [--save] socket.io`
* Using with Node http server:

**Server (app.js):**
``` 
var app = require('http').createServer(handler);
var io = require('socket.io')(app);
var fs = require('fs');

app.listen(80);

function handler (req, res) {
    fs.readFile(__dirname + '/index.html',
    function (err, data) {
        if (err) {
            res.writeHead(500);
            return res.end('Error loading index.html');
        }
        res.writeHead(200);
        res.end(data);
    });
}
```
**Client (index.html):**
```
<script src="/socket.io/socket.io.js"></script>
<script>
    var socket = io('http://localhost');
    socket.on('news', function (data) {
	console.log(data);
	socket.emit('my other event', { my: 'data' });
    });
</script>
```
* Using with Express:
**Server (app.js):**
```
var app = require('express')();
var server = require('http').Server(app);
var io = require('socket.io')(server);

server.listen(80);
// WARNING: app.listen(80) will NOT work here!

app.get('/', function (req, res) {
	res.sendFile(__dirname + '/index.html');
});

io.on('connection', function (socket) {
	socket.emit('news', { hello: 'world' });
	socket.on('my other event', function (data) {
		console.log(data);
	});
});
```
**Client (index.html):**
```
<script src="/socket.io/socket.io.js"></script>
<script>
	var socket = io.connect('http://localhost/');
	socket.on('news', function (data) {
		console.log(data);
		socket.emit('my other event', { my: 'data' });
	});
</script>
```
### 4. Namespaces:
- Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
- This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.
- Default namespace: "/"
- Custom namespaces: "/[name of space]"

**Server:**
```
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
	console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```
**Client:**
```
const socket = io('/my-namespace');
```
### 5. ROOMS:
- Within each namespace, you can also define arbitrary channels that sockets can join and leave.
- Join:
```
io.on('connection', function(socket){
	socket.join('some room');
	socket2.join('some room');
});
```
- Send event to all socket in room: `io.to('some room').emit('some event');`
- Default room: Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id.
### 6. EMIT CHEATSHEET:
```
io.on('connect', onConnect);
	function onConnect(socket){
	  // sending to the client
	  socket.emit('hello', 'can you hear me?', 1, 2, 'abc');

	  // sending to all clients except sender
	  socket.broadcast.emit('broadcast', 'hello friends!');

	  // sending to all clients in 'game' room except sender
	  socket.to('game').emit('nice game', "let's play a game");

	  // sending to all clients in 'game1' and/or in 'game2' room, except sender
	  socket.to('game1').to('game2').emit('nice game', "let's play a game (too)");

	  // sending to all clients in 'game' room, including sender
	  io.in('game').emit('big-announcement', 'the game will start soon');

	  // sending to all clients in namespace 'myNamespace', including sender
	  io.of('myNamespace').emit('bigger-announcement', 'the tournament will start soon');

	  // sending to a specific room in a specific namespace, including sender
	  io.of('myNamespace').to('room').emit('event', 'message');

	  // sending to individual socketid (private message)
	  io.to(`${socketId}`).emit('hey', 'I just met you');

	  // WARNING: `socket.to(socket.id).emit()` will NOT work, as it will send to everyone in the room
	  // named `socket.id` but the sender. Please use the classic `socket.emit()` instead.
	  // sending with acknowledgement
	  socket.emit('question', 'do you think so?', function (answer) {});

	  // sending without compression
	  socket.compress(false).emit('uncompressed', "that's rough");

	  // sending a message that might be dropped if the client is not ready to receive messages
	  socket.volatile.emit('maybe', 'do you really need it?');

	  // specifying whether the data to send has binary data
	  socket.binary(false).emit('what', 'I have no binaries!');

	  // sending to all clients on this node (when using multiple nodes)
	  io.local.emit('hi', 'my lovely babies');

	  // sending to all connected clients
	  io.emit('an event sent to all connected clients');
	};
```
**Note:** The following events are reserved and should not be used as event names by your application:
```
		error
		connect
		disconnect
		disconnecting
		newListener
		removeListener
		ping
		pong
```
### 7. REFERENCES:
- Index: https://socket.io
- Server API: https://socket.io/docs/server-api/
- Client API: https://socket.io/docs/client-api/