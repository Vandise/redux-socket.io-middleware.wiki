This wiki is intended to be an extension of the initial documentation provided in the [README](https://github.com/Vandise/redux-socket.io-middleware/blob/master/README.md). It provides specific examples on how to transmit, received, and handle native socket.io messages.

## Basic Usage
The following is an example that allows a client to connect to a server and increment / decrement a value. The following assumes socket.io knowledge. For this example, use the following as the test server:

```js
// server.js
var value = 0;

var http = require('http');
var app = http.createServer(function(req, res) {
  res.writeHead(200, {'Content-Type': 'application/json'});
  res.end(JSON.stringify({ value: value }));
});


app.listen(44500);

var io = require('socket.io').listen(app);

io.on('connection', function(socket) {

  console.log('connected', value);

  socket.on('INCREMENT', function(data) {
    console.log('increment', value, data);
    value += 1;
    socket.emit('SET_VALUE_FROM_SERVER', { value: value });
  });
  socket.on('DECREMENT', function(data) {
    console.log('decrement', value, data);
    value -= 1;
    socket.emit('SET_VALUE_FROM_SERVER', { value: value });
  });

  socket.on('disconnect', function() {
    console.log('Got disconnect!');
  });
});
```