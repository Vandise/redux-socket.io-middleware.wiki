# Introduction
Server events are messages being sent from the server to the client (web browser). This excludes events such as `connect`, `disconnect`, `reconnect`, etc. These are native socket.io events and are treated as "state" events by the middleware and must be handled differently.

An array of events should be provided to the middleware, with each event being an object comprised of:

- An action property
- A dispatch function

Where the action is a string, "event", to be dispatched from Redux. These only have to be unique among server events. A corresponding client event to update the store is permitted.

The dispatch function accepts three parameters in the following order:

- A reference to the emitted action
- The data sent from the server
- A reference to the stores "dispatch" function

```js
import * as socketMiddleware from 'socket.io-middleware';

const dispatch = (action, data, dispatch) => {
  dispatch({
    type: 'COUNTER_SET_VALUE_EVENT',
    payload: data,
  });
};

const COUNTER_SET_VALUE_EVENT = {
  action: 'COUNTER_SET_VALUE_EVENT',
  dispatch,
};

socketMiddleware.socketio( null, [], [ COUNTER_SET_VALUE_EVENT ], [], "COUNTER_MIDDLEWARE_CONNECT" );
```