# Introduction
Client Events are events sent from the client (web browser) to the server. An array of events should be provided to the middleware, with each event being an object comprised of:

- An `action` property
- A `dispatch` function

Where the action is a unique string, "event", to be dispatched from Redux.

The dispatch function accepts three parameters in the following order:

- A reference to the socket
- The Redux store
- The action sent from redux

```js
import * as socketMiddleware from 'socket.io-middleware';

const dispatch = (socket, store, action) => {
  // dispatch an action with the store to the server
  socket.emit(action.type, action.payload);
};

const COUNTER_CHECK_CLIENT_VERSION_EVENT = {
  action: "COUNTER_CHECK_CLIENT_VERSION",
  dispatch,
};

socketMiddleware.socketio( null, [ COUNTER_CHECK_CLIENT_VERSION_EVENT ], [], [], "COUNTER_MIDDLEWARE_CONNECT" );
```